# GitLab CI

GitLab builds our main repositories after every change. The jobs run in Docker containers on the servers of the university and on two
servers in our lab, `goal` and `ball`.

## Add a job

Create a file `.gitlab-ci.yml` in the root of your repository and push it:

```yaml
hello:
  script:
    - echo "I am running inside a CI job"
```

GitLab now runs the job `hello` for every change. All options are in the [GitLab documentation](https://docs.gitlab.com/ee/ci/yaml/),
and our existing pipelines are good examples.

### Choose a server

Tags decide which server runs a job. With the tag `goal` you can use the GPU:

```yaml
train:
  tags:
    - goal
  script:
    - nvidia-smi
```

If a server has several tags, you have to list all of them.

Use the servers of the university for jobs without special needs. They limit how much you can run, so if you push often, don't run the
pipeline for every commit.

## Our pipelines

!!! warning "Partly outdated"
    This section describes the pipelines for the NAO.

### Linux toolchain

The [toolchain](https://github.com/BerlinUnited/linuxtoolchain) pipeline builds the Docker image in which our robot code is compiled.
When it is done, it starts the pipeline of `naoth-2020`.

| File | Purpose |
| --- | --- |
| `Dockerfile.base` | Image with all system and Python packages, based on Ubuntu 18.04. It is separate because it rarely changes, which saves time. |
| `Dockerfile` | Builds the toolchain libraries on top of the base image and sets the environment variables for compiling |
| `.dockerignore` | Files that are not copied into the image |
| `.gitlab-ci.yml` | The jobs. Jobs in the same stage run in parallel, stages run one after the other. |

The image is stored in the registry of our GitLab.

### Robot code

The pipeline of [naoth-2020](https://github.com/BerlinUnited/NaoTH) runs in the toolchain image. The version on GitHub is updated once
a year.

| Job | Result |
| --- | --- |
| `cppcheck` | A file with all warnings of cppcheck. Merge requests show what changed. |
| `compile_nao_gcc`, `compile_nao_clang` | The program for the NAO, to download |
| `compile_local_gcc` | The program for a PC |
| `pages` | [Web page with the cppcheck warnings](https://pages.cms.hu-berlin.de/berlinunited/naoth-2020/) |
| `publish_naoth_docker` | Docker image with everything compiled |
| `publish_naoth_python` | Our Python package `naoth` |

### NAO image

This experimental pipeline builds the Softbank and the Ubuntu image for the NAO. It is based on unreleased work of the Nao Devils.

## Set up a runner

`ball.informatik.hu-berlin.de` and `goal.informatik.hu-berlin.de` each run a GitLab runner. To set up another one:

1. [Install the runner](https://docs.gitlab.com/runner/install/linux-repository.html):

    ```bash
    curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
    sudo apt-get install gitlab-runner
    ```

2. Create a runner in the settings of our GitLab group and copy its token. Never put the token into the documentation or a repository.
3. Register the runner with this token:

    ```bash
    sudo gitlab-runner register --url https://scm.cms.hu-berlin.de --token <token>
    ```

4. To use the GPU, [enable it](https://docs.gitlab.com/runner/configuration/gpus.html) in `/etc/gitlab-runner/config.toml`.

### Free disk space

Runners keep a lot of volumes and images to make jobs faster. A daily cron job deletes old ones. Edit it with `sudo crontab -e`:

```bash
55 23 * * * /usr/share/gitlab-runner/clear-docker-cache prune-volumes >/dev/null 2>&1
55 23 * * * docker image prune -f
```

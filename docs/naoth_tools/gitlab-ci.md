# GitLab CI

GitLab builds our robot code for you. This page shows what the pipelines do, how to get the finished programs, and how to build in the
same Docker image on your own computer.

## When does it build?

The pipeline of [naoth-2020](https://scm.cms.hu-berlin.de/berlinunited/naoth-2020) runs when:

- you push to a branch that has a merge request to `develop`
- something is merged or pushed to `develop`
- you start it yourself under **Build → Pipelines → New pipeline**
- the toolchain pipeline starts it, to test a new toolchain

A push to any other branch doesn't build anything. This includes `booster_2027`.

!!! warning "The CI isn't ready for `booster_2027` yet"
    Its toolchain has no finished Docker image, so the jobs would use the one for the NAO. Build for the K1 on your own computer.
    [Ticket #328](https://scm.cms.hu-berlin.de/berlinunited/naoth-2020/-/work_items/328) is about changing this.

## What does it build?

The settings are in `.gitlab-ci.yml` in the root of the repository. Every branch has its own version of this file.

| Job | Result | Branch |
| --- | --- | --- |
| `compile_local_clang` | The simulators for a Linux PC, for example `logsimulator` and `dummysimulator` | all |
| `compile_nao_clang` | `naoth` and `lola_adaptor` for the NAO, and the compiled behavior | `develop` |
| `compile_booster_clang` | `naoth` for the K1, and the compiled behavior | `booster_2027` |
| `publish_naoth_docker` | A Docker image with the code and everything the other jobs compiled | all |
| `publish_naoth_python_pypi` | Our Python package `naoth` on PyPI. Runs only when `Utils/py/naoth` changes on `develop`, or with the variable `PUBLISH_NAOTH`. | all |

The first three jobs only check that the code compiles. There are no automatic tests yet.

## Download the programs

This is the easiest way to get a build. You don't need Docker.

1. Open **Build → Pipelines** in naoth-2020 and select the pipeline of your branch or merge request.
2. Select the job, for example `compile_nao_clang`.
3. Select **Download** under **Job artifacts**.

In the zip file you find:

| Folder | Content |
| --- | --- |
| `NaoTHSoccer/dist/Nao` | The programs for the NAO |
| `NaoTHSoccer/dist/Native` | The programs for a Linux PC |
| `NaoTHSoccer/Config` | The configuration with the compiled behavior `behavior-ic.dat`. Only in the job for the robot. |

GitLab deletes the files after 4 weeks, but keeps those of the latest successful pipeline of each branch.

??? tip "Download in the terminal"
    With [glab](https://gitlab.com/gitlab-org/cli) you get the latest successful build of a branch. Run this inside your clone of naoth-2020:

    ```sh
    glab job artifact develop compile_nao_clang --path build-from-ci
    ```

## Use the Docker images

Our GitLab stores two kinds of images:

| Image | Content |
| --- | --- |
| [`berlinunited/tools/linuxtoolchain`](https://scm.cms.hu-berlin.de/berlinunited/tools/linuxtoolchain/container_registry) | Compilers and libraries. The CI builds in the image with the tag `master`. |
| [`berlinunited/naoth-2020`](https://scm.cms.hu-berlin.de/berlinunited/naoth-2020/container_registry) | The toolchain, our code in `/naoth/repo` and the compiled programs |

The tag of a `naoth-2020` image is the name of the branch, with `_` instead of `/`: `vision/new-ball` becomes `vision_new-ball`.
Every two weeks GitLab deletes images older than 14 days. It keeps `develop` and the 10 newest.

### Log in

You need this once per computer.

1. Create a [personal access token](https://scm.cms.hu-berlin.de/-/user_settings/personal_access_tokens) with the scope `read_registry`.
2. If the server doesn't answer, connect to the VPN of the HU.
3. Log in with your GitLab user name, and the token as password:

    ```sh
    docker login scm.cms.hu-berlin.de:4567
    ```

### Get the programs out of an image

1. Create a container. It doesn't have to run:

    ```sh
    docker create --name naoth scm.cms.hu-berlin.de:4567/berlinunited/naoth-2020:develop
    ```

2. Copy the programs and the configuration:

    ```sh
    docker cp naoth:/naoth/repo/NaoTHSoccer/dist .
    docker cp naoth:/naoth/repo/NaoTHSoccer/Config .
    ```

3. Delete the container:

    ```sh
    docker rm naoth
    ```

## Build like the CI on your computer

Use this when a job fails and you want to find out why, or when you don't want to install the toolchain. It works for `develop`. For the
K1, [set up the toolchain](../guides/setup/naoth_code_setup.md#set-up-the-toolchain) instead.

Your clone is mounted into the container, so the results are in `NaoTHSoccer/dist` as usual. The option `--user` makes sure that the new
files belong to you.

1. [Log in](#log-in).
2. Open a terminal in the root of your clone of naoth-2020.
3. Tell the build where the NAO compiler is. This replaces an existing `projectconfig.user.lua`, so save yours first:

    ```sh
    cat > NaoTHSoccer/Make/projectconfig.user.lua <<'EOF'
    NAO_CTC = "/naoth/toolchain/toolchain_nao_ubuntu"
    if PLATFORM == "Nao" then
        _OPTIONS["crosscompiler"] = "clang"
    end
    EOF
    ```

4. Start a terminal in the container:

    ```sh
    docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD:/naoth/repo" -w /naoth/repo/NaoTHSoccer/Make \
      scm.cms.hu-berlin.de:4567/berlinunited/tools/linuxtoolchain:master bash
    ```

5. Compile in this terminal, for the NAO:

    ```sh
    ./compileGame.sh -j 4
    ```

    or the simulators:

    ```sh
    export CC=clang CXX=clang++ LD=ld.lld
    premake5 gmake --protoc
    cd ../build/gmake
    make all -j 4
    ```

## When a job fails

Select the failed job and read its log from the bottom up. The first error of the compiler is usually the important one.

| Problem | Solution |
| --- | --- |
| `cd: ../build/gmake2: No such file or directory` | Your branch is old and has an old `.gitlab-ci.yml`. Rebase it on `develop`. |
| No pipeline starts | Check that the branch has a merge request to `develop`. Reopening a merge request [doesn't start one](https://gitlab.com/gitlab-org/gitlab/-/issues/31116), so start it yourself. |
| The job waits and never starts | No server matches its `tags`, or all are busy. See [Servers](#servers). |
| It compiles for you, but not in the CI | [Build like the CI](#build-like-the-ci-on-your-computer) |

## How the toolchain image is built

The pipeline of the [toolchain](https://scm.cms.hu-berlin.de/berlinunited/tools/linuxtoolchain) builds the image in which our code is
compiled:

1. `build_base_image` installs the system packages on Ubuntu (`Dockerfile.base`). It only runs when this file changes, or with the
   variable `BUILD_BASE_IMAGE`.
2. `build_and_deploy` adds our compilers and libraries (`Dockerfile`).
3. `build_naoth` starts the pipeline of naoth-2020 on `develop` with the new image.

Steps 2 and 3 run for merge requests to `master`, on `master`, and when you start the pipeline yourself.

!!! warning "Two branches use the same base image"
    `master` (NAO, Ubuntu 24.04) and `booster_2027` (K1, Ubuntu 26.04) store their base image under the same tag,
    `toolchain_base_image`. The one that was built last wins. Before you build the image on one of the branches, start its pipeline
    with `BUILD_BASE_IMAGE` set to `1`.

The variable `TOOLCHAIN_DOCKER_IMAGE` in the CI settings of naoth-2020 decides which image its jobs use. To build with another one, set
this variable when you start a pipeline.

## Servers

The jobs run in Docker containers on these servers:

| Runner | Belongs to |
| --- | --- |
| `scm2` | The university, shared with everyone on this GitLab |
| `vat` | Our GitLab group |

The university limits how much you can run, so don't build every commit of every branch.

### Set up another runner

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

4. To use a GPU, [enable it](https://docs.gitlab.com/runner/configuration/gpus.html) in `/etc/gitlab-runner/config.toml`.

If you give the runner tags, only jobs that list them under `tags` in `.gitlab-ci.yml` can use it.

### Free disk space

Runners keep a lot of volumes and images to make jobs faster. A daily cron job deletes old ones. Edit it with `sudo crontab -e`:

```bash
55 23 * * * /usr/share/gitlab-runner/clear-docker-cache prune-volumes >/dev/null 2>&1
55 23 * * * docker image prune -f
```

## Add a pipeline to another repository

Create a file `.gitlab-ci.yml` in the root of the repository and push it:

```yaml
hello:
  script:
    - echo "I am running inside a CI job"
```

GitLab now runs the job `hello` for every push. All options are in the [GitLab documentation](https://docs.gitlab.com/ee/ci/yaml/).

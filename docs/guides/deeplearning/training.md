# Train a model

These rules make sure that somebody else can repeat your training later:

- **Code** goes into the [naoth-deeplearning](https://scm.cms.hu-berlin.de/berlinunited/tools/naoth-deeplearning) repository.
- **Datasets** are published on [datasets.naoth.de](https://datasets.naoth.de).
- **Trained models** are published on [models.naoth.de](https://models.naoth.de).
- **Every run** is recorded in our MLflow.

On shared servers, train in a Docker container and don't use all of the resources.

## Train in Docker

This example trains a TensorFlow model from a folder like this:

```text
ball_detection_tf/
├── my_cool_dataset.pkl
└── train.py
```

1. Go to the folder and start a container:

    === "With a GPU"

        ```bash
        docker run -it --privileged -v ${PWD}:/mycode --gpus all --cpuset-cpus="0-3" --ipc host -w /mycode tensorflow/tensorflow:latest-gpu /bin/bash
        ```

    === "Without a GPU"

        ```bash
        docker run -it --privileged -v ${PWD}:/mycode --cpuset-cpus="0-3" --ipc host -w /mycode tensorflow/tensorflow:latest /bin/bash
        ```

    `--cpuset-cpus="0-3"` limits the container to four CPU cores.

2. You are now in a shell inside the container. Your folder is available as `/mycode`. Run your script as usual:

    ```bash
    python train.py
    ```

!!! gap "Missing content"
    - The address of our MLflow and how to connect a training to it
    - How to run a training in the background
    - How to avoid files that belong to `root`. Setting a user with `-u $(id -u):$(id -g)` gives an error that can perhaps be ignored.
    - An example with PyTorch

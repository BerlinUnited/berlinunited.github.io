---
status: incomplete
---

# NVIDIA driver on the lab servers

Install the driver on the `goal` server:

```sh
sudo ubuntu-drivers install
```

Then check that it finds the GPU:

```sh
nvidia-smi
```

To train a model on the server, continue with [Train a model](../guides/deeplearning/training.md).

!!! gap "Missing content"
    How to make the GPU available inside a Docker container

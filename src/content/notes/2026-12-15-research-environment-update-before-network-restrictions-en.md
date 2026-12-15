---
title: "Updating and Retesting the Research Environment Before Moving to a Restricted Network"
description: "I ran a GPU training step with stable TensorFlow 2.22, rebuilt three Python environments and recovered the llama.cpp source offline. After reconnecting, I updated OpenSSL and restored a new WSL backup."
lang: en
translationKey: research-environment-update-before-network-restrictions
pubDatetime: 2026-12-15T00:00:00+09:00
tags:
  - research-journey
  - windows
  - workstation
  - wsl2
  - offline
  - reproducibility
  - tensorflow
featured: false
draft: false
---

These are two of the results I recorded in September at the end of [“Validating the Research Environment Under Physical Network Isolation”](/notes/en/end-to-end-offline-research-environment-validation/).

```text
End-to-End Offline Research Environment = PASS
Stable TensorFlow GPU Path = PENDING
```

In September, with the network disconnected, I could run PyTorch computations on the GPU, load a local model and create fresh Python environments from the packages I had kept. The TensorFlow build that ran a matrix multiplication and compiled it with XLA on the same GPU was `tf-nightly`. I planned to test the stable release once `2.22` became available.

I also had a reason to revisit the llama.cpp source recovery. In September I had tried to clone a Git bundle into a new repository while disconnected. The clone failed. I reconnected, created a replacement bundle and cloned it successfully, but I ended the test there.

On 14 and 15 December, as I updated the workstation for a move to a restricted network, I tested the stable TensorFlow release on the GPU and recovered the source from the replacement bundle offline. This is the ninth Note in my Windows research workstation series.

## 1. Which errors persisted in PowerShell?

Before updating anything, I tried to run the existing Python projects and check WSL and the GPU. Several things failed at once. I could not list the WSL distributions, the NVIDIA Management Library (NVML) failed to report the GPU, and Windows blocked some Python executables before the interpreter could start.

On the same laptop, I opened Windows PowerShell without administrator privileges and reran the commands that had failed in the isolated Codex environment.

| Check                                            | Isolated environment | Regular PowerShell           |
| ------------------------------------------------ | -------------------- | ---------------------------- |
| List WSL distributions                           | `Wsl/E_ACCESSDENIED` | Ubuntu started               |
| Query the NVIDIA GPU                             | NVML error `255`     | RTX 5060 Laptop GPU detected |
| Run the same Windows project's Python executable | `WinError 4551`      | `WinError 4551`              |

In WSL launched from the regular session, I could also run a CUDA matrix multiplication with PyTorch. I kept the existing Ubuntu distribution and NVIDIA driver in place.

The Windows Python executable still failed. I matched the time of the attempts against Windows Code Integrity events and found records of Smart App Control blocking some Python and llama.cpp executables. The signature checks at the time could not find signatures for those files either.

I kept the security settings in place. In December I tested the Python projects in WSL2 and ran local inference with the existing **Ollama** installation on Windows. I could not repeat the September tests of native Windows Python and llama.cpp under the same conditions.

## 2. Why I kept the existing projects

Replacing packages in the September environments would have made it harder to go back and check an earlier result on the same laptop if an update failed. I kept the virtual environments and their dependency records, and created the December projects in new directories.

| Component             | Tested in September             | Tested in December         |
| --------------------- | ------------------------------- | -------------------------- |
| TensorFlow on the GPU | `tf-nightly 2.22.0-dev20260923` | `tensorflow-cuda13 2.22.0` |
| PyTorch               | `2.14.0+cu132`                  | `2.15.0+cu132`             |
| Transformers          | `5.17.0`                        | `5.27.1`                   |
| Accelerate            | `1.15.0`                        | `1.16.0`                   |

I ran Ubuntu `26.04.1 LTS` under WSL2. The NVIDIA driver on Windows was `616.92`. I prepared CPython `3.12.16` and uv `0.13.15` for three virtual environments. TensorFlow had its own environment, PyTorch and Transformers shared another, and I ran JupyterLab from the third.

The two frameworks used different versions of the CUDA runtime and cuDNN. The TensorFlow environment contained CUDA runtime `13.5.76` and cuDNN `9.29.0.40`. The PyTorch environment used `13.2.86` and `9.26.0.51` respectively. I set the library and compiler tool paths for the TensorFlow process alone. I left CUDA Toolkit `13.4` on Windows unchanged. The installer I had kept in September was for release `13.4.2`.

## 3. Testing the stable TensorFlow release

In September, TensorFlow `2.21.0` installed but could not find the GPU. With `2.20.0` I could see the RTX 5060, but running a computation produced `CUDA_ERROR_INVALID_PTX` and `CUDA_ERROR_INVALID_HANDLE`. This time I followed device discovery through to the calculation itself and checked where it ran.

After installing [the stable TensorFlow build for CUDA 13](https://pypi.org/project/tensorflow-cuda13/2.22.0/), I checked that there was only one TensorFlow distribution in the environment. I enabled memory growth and disabled automatic placement on another device when an operation could not run on the requested one.

```python
tf.config.set_soft_device_placement(False)
g = tf.config.list_physical_devices("GPU")
```

I checked that there was exactly one GPU, then called `tf.config.experimental.set_memory_growth(g[0], True)`. TensorFlow reported an NVIDIA GeForce RTX 5060 Laptop GPU with compute capability `12.0`.

I started with a `2048 × 2048` FP32 matrix of ones. Multiplying it by itself gives a sum of 2,048 ones at each position. I ran the multiplication twice on the GPU. On each run I checked the output shape and device, and verified that every element was finite and equal to `2048`.

I then tested XLA, which compiles TensorFlow operations into code for the target device. I reduced the matrix size to `1024 × 1024` and used `jit_compile=True` to compile the following function for the GPU.

```python
@tf.function(jit_compile=True, autograph=False)
def jit_product(x, y):
    return tf.linalg.matmul(x, y)
```

Every element was `1024`. I also found the `dot` operation for the multiplication in HLO, the compiler's intermediate representation. The `ptxas` log warned of register spills to local memory, with 4 bytes of stores and 4 bytes of loads. The numerical checks passed. I did not measure the effect of the spills on execution time.

## 4. Did the weights change?

I then built a small convolutional neural network (CNN) and ran a single training step. The input was a batch of four synthetic `32 × 32` images with three channels, and there were three classes. I computed the loss after convolution, ReLU, averaging over the spatial dimensions and a final matrix multiplication.

Using `tf.GradientTape`, I computed gradients for the convolution filters and the weights of the final layer. I checked that both gradients were on the GPU and contained finite values, then applied one update with a learning rate of `0.01`.

| Measurement                                        | Observed value             |
| -------------------------------------------------- | -------------------------- |
| Loss before the update                             | `1.102782`                 |
| Largest absolute change in the convolution filters | Approximately `0.00004357` |
| Largest absolute change in the final layer weights | Approximately `0.00018350` |

Both sets of weights changed. I also verified that the process had loaded cuDNN. This single step covered the forward pass, backpropagation and the weight update on the GPU. I did not assess accuracy or stability over a long training run.

I could now mark the stable TensorFlow GPU path, left `PENDING` in September, as `PASS`. The next question was whether I could recreate the environment without internet access.

## 5. PyTorch operations and a local model's reply

I also ran an FP32 matrix multiplication in PyTorch. To test a CUDA operation in torchvision `0.29.2+cu132`, I used non-maximum suppression (NMS). When an object detector draws several boxes around the same object, NMS keeps the highest-scoring box and removes lower-scoring boxes that overlap it too closely.

I gave the first two boxes identical coordinates and placed a third box separately. Their scores were `0.9`, `0.8` and `0.7` respectively. I set the threshold to `0.5` for intersection over union (IoU), the area shared by two boxes divided by the area they cover together. Above that threshold, NMS removes the lower-scoring box.

As expected, the higher-scoring first box and the separate third box survived. The returned indices were `[0, 2]`, and the tensor containing them was on the GPU. I also checked backpropagation and a weight update with a small linear layer.

With Transformers, I loaded Qwen3-0.6B from the shared model store in FP16. I checked that all the parameters were on the GPU and passed in `Say OK`. With sampling disabled and a limit of eight new tokens, I got the following continuation.

```text
, I'm going to be the one
```

I did not get the requested `OK`. Later, while disconnected, I got the same eight tokens in the environment restored from the WSL backup and in the one I built from the packages I had kept. I could load the local weights and repeat generation on the GPU. Assessing how well the model followed instructions would require a separate choice of inputs and scoring criteria.

## 6. What I kept for reinstallation

I kept the Linux builds of CPython and uv alongside the Python packages. To create an empty virtual environment, I first needed a Python interpreter. If uv tried to download one during recovery, I could get stuck at the first step even with every package file on hand.

For TensorFlow I kept 47 Python installation packages in wheel format and two archives, one for Python and one for uv. I stored the wheels for the PyTorch and Transformers project and for JupyterLab in a shared directory. They contained 89 and 88 installed packages respectively, but I needed only 141 distinct wheels for the two environments together. I added the two archives for Python and uv to that set as well.

On Windows I separated the files for reinstalling current versions from the candidates for an upgrade. For **Visual Studio Code**, I also checked the installation scope. The installation on the laptop was available to all users. In September I had kept the **User Installer** for a single account. I retained it and added the **System Installer**, the matching VS Code Server for WSL and the extension packages.

I also obtained newer releases of Git for Windows, uv for Windows and Visual Studio Code. I left the installed Windows versions in place.

## 7. Creating new environments while disconnected

With the original WSL distribution stopped, I exported it to a TAR archive and imported it under a different name as a WSL2 distribution. I still had internet access at this point. I checked that the restored distribution had its own virtual disk and started with the expected default user.

Before disconnecting, I tested TCP access to the same external endpoint from both Windows and WSL, as well as local loopback connectivity on each. Once both tests had succeeded on both systems, I disconnected the external network. At all six subsequent checks through to the end of the session, the external connections failed and loopback remained available. The count of active physical network adapters was zero immediately after disconnection and again at the end.

I first ran the tests in the virtual environments that came with the restored distribution. Then I created a new directory in that same distribution, unpacked the copies of Python and uv I had kept, and built three new environments from scratch without copying the existing virtual environments.

The following uv options controlled what the installation could use.

| Options                              | Condition                                                      |
| ------------------------------------ | -------------------------------------------------------------- |
| `--offline`, `--no-python-downloads` | No external lookups or automatic Python downloads              |
| `--no-cache`                         | No reliance on the existing uv cache                           |
| `--no-index`, `--find-links`         | Select packages from the specified local wheel directory       |
| `--require-hashes`, `--no-build`     | Check recorded hashes and install without building from source |

Each project's `requirements.lock` recorded the selected package versions and file hashes. After installation, I checked the dependencies and compared the installed package lists. I then repeated the tests I had run in the restored environments.

| Test                                                         | Restored | Fresh installation |
| ------------------------------------------------------------ | -------- | ------------------ |
| TensorFlow GPU discovery, matrix multiplication, XLA and CNN | 4/4      | 4/4                |
| PyTorch CUDA operations and Qwen generation                  | 2/2      | 2/2                |
| Default and GPU Jupyter kernels                              | 2/2      | 2/2                |

For Jupyter I executed notebook files and read the results back. In the default kernel I checked that the sum of the integers from 1 to 10 was `55`. In the GPU kernel I multiplied a `512 × 512` matrix of ones by itself and checked that every element was `512`. I also checked the Python executable path reported by each kernel.

Both kernels reported loopback addresses, but the warning about unencrypted TCP communication remained. I did not repeat the kernel selection steps in the Visual Studio Code Remote WSL interface this time.

## 8. Returning to the replacement llama.cpp bundle

In September, I had tried to create a new repository from a file that had passed `git bundle verify`. The clone failed with an error reporting a missing parent commit. I kept that file for investigation and made a replacement bundle.

This time I cloned the replacement into a separate directory while the external network was disconnected. I used `--no-local` and `--no-hardlinks` and selected tag `b10964`. In the clone, I looked up the commits referenced by `HEAD` and the tag separately.

```text
b29c606e28a01b1bc8c1351026a0fa6e616bf6c4
```

Both resolved to the commit I had recorded in September. The repository passed `git fsck --full` and the working tree was clean. I had now completed the source recovery offline, including the step I had finished after reconnecting in September.

I could not include a fresh native build of llama.cpp on Windows or inference with a GGUF model in this round of testing. For local inference on Windows I used Ollama `0.40.22` with the existing `qwen3.5:4b` model. I received `OK` on the command line. The local API returned HTTP `200` and reported two generated tokens.

## 9. Retesting after a WSL distribution restart

Finally, I waited until the test distribution disappeared from the list of running distributions and started it again. The network was still disconnected. TensorFlow matrix multiplication, the PyTorch CUDA checks and Qwen generation all passed.

I ran eight tests in the restored environments, eight in the fresh installations and three after restarting the distribution. The total of 19 Python environment tests includes repetitions under different conditions. I restarted the test distribution only. I did not reboot Windows.

## 10. Why I made another backup after the security update

One issue remained with the WSL backup I had just tested. Comparing the installed packages with [Ubuntu's OpenSSL security notice USN-9466-1](https://ubuntu.com/security/notices/USN-9466-1), I found that their versions predated the fixes. If I updated only the original Ubuntu distribution and kept relying on that backup, the next restore would take me straight back to the earlier packages.

After reconnecting, I simulated the upgrade using the official Ubuntu `26.04 LTS` package indexes. Alongside `openssl` and `libssl3t64`, the two packages I had checked first, I found `openssl-provider-legacy` at the same revision. The simulation showed that I could upgrade the three together without adding or removing any other packages.

| Package                   | Before             | After              |
| ------------------------- | ------------------ | ------------------ |
| `openssl`                 | `3.5.5-1ubuntu3.5` | `3.5.5-1ubuntu3.8` |
| `libssl3t64`              | `3.5.5-1ubuntu3.5` | `3.5.5-1ubuntu3.8` |
| `openssl-provider-legacy` | `3.5.5-1ubuntu3.5` | `3.5.5-1ubuntu3.8` |

The first attempt stopped before installation. My preliminary check used process names alone to decide whether the package manager was busy. The first log did not record what that process was actually doing.

I revised the check to look for locks held by the package manager and to distinguish a service waiting for a shutdown signal. On the next run, I found one such service and no active package operations or locks. I did not terminate any services or delete lock files.

I compared the downloaded files with the SHA-256 hashes in the official indexes and applied just the three packages to the original Ubuntu distribution. The before and after inventories confirmed three changes. Since `openssl version` reported `3.5.5`, I used `dpkg-query` to check the Ubuntu package revisions. I loaded the default and legacy OpenSSL providers and tested a SHA-256 calculation. All eight Python environment tests passed again in the original distribution.

## 11. Checking the new WSL archive and its restored environment

I kept the pre-update TAR archive and its test distribution. Once the original Ubuntu distribution had stopped, I exported it again. This time, before importing the new archive, I read `/var/lib/dpkg/status` inside it. All three packages were recorded at `3.5.5-1ubuntu3.8`.

The new archive was 37.27 GiB. I imported it into WSL2 under another name, checked the three package revisions and tested OpenSSL in the restored distribution. I compared the package lists for all three Python environments with those in the updated original. The same eight tests passed. The SHA-256 hashes I calculated immediately after export, after the recovery tests and during the final independent check all matched.

These were the results I could add to the record in December.

| Check                                                                                      | Result |
| ------------------------------------------------------------------------------------------ | ------ |
| GPU computation and one training step with stable TensorFlow `2.22.0`                      | `PASS` |
| Reconstruction of three Python environments while disconnected                             | `PASS` |
| Recovery from the replacement llama.cpp bundle while disconnected                          | `PASS` |
| Restoring and testing the updated WSL backup as a separate distribution after reconnection | `PASS` |

The environment I tested offline and the one in my final backup differed in their OpenSSL package revisions. After the update, all eight tests passed in both the original distribution and the new restore, without repeating the disconnection test.

When I loaded Qwen in the restored distribution, it still read the model from the Windows drive. The new TAR archive and the restored virtual disk are on that same drive. Recovering onto another storage device would require the models, installation files and a working GPU environment on the host. How this configuration behaves under the security and network policies of the target environment remains to be tested there.

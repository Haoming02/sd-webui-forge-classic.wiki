> *If you don't understand, just go ask a LLM or something...*

### Installation Guide for Linux & macOS

0. Prepare a package manager
    - for **Linux**, use what comes with your Distro
    - for **macOS**, see [Homebrew](https://brew.sh/) for example

1. Install [git](https://git-scm.com/)
    - **e.g.**

    ```bash
    brew install git
    ```

2. Install [FFmpeg](https://www.ffmpeg.org/)
    - **e.g.**

    ```bash
    brew install ffmpeg
    ```

3. Install [uv](https://github.com/astral-sh/uv)
    - **e.g.**

    ```bash
    brew install uv
    ```

<br>

> [!Tip]
> You may need to restart the **Terminal** here

<br>

4. Clone the repository

```bash
git clone https://github.com/Haoming02/sd-webui-forge-classic sd-webui-forge-neo --branch neo
```

5. Setup virtual environment for Python

```bash
cd sd-webui-forge-neo
uv venv venv --python 3.13 --seed
```

6. Give permission to the launch scripts

```bash
chmod +x ./webui.sh
chmod +x ./webui-user.sh
```

7. **(Optional)** Modify the `COMMANDLINE_ARGS` in `webui-user.sh`

8. Launch the WebUI by:

```bash
./webui-user.sh
```

<br>
<hr>
<br>

> [!Note]
> For **Linux**, you may need to install additional development tools (**e.g.** `gcc`)

> [!Note]
> For **macOS**, you may need to uncomment the `TORCH_COMMAND` line to install regular PyTorch instead of the CUDA variant

> [!Tip]
> If you get the error `Cannot locate TCMalloc`, try install `libtcmalloc-minimal4`

> [!Important]
> **None** of the attention packages works on **macOS**...

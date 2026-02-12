<h3 align="center"><i>10% Speed Up</i></h3>
<p align="right"><sup><b><i>for Free</i></b></sup></p>

#### Prerequisite

0. CUDA Version: **13.0**
    - **RTX 20** or later GPU
    - **580** or newer Driver

> You do **not** need to install `CUDA Toolkit`

1. Download [cuDNN 9.16.0](https://developer.nvidia.com/cudnn-downloads)
2. Select `Custom (Advanced)` option, and install the `cu130` version

#### Setup

1. Install `torch==2.9.1+cu130` to the WebUI `venv`
2. Go to the `bin` folder of the cuDNN directory
    > **e.g.** `C:\Program Files\NVIDIA\CUDNN\v9.16\bin\13.0`
3. Copy all **8** `.dll` files into the PyTorch library *(override)*
    > **e.g.** `~\sd-webui-forge-classic\venv\Lib\site-packages\torch\lib`
4. ...
5. Profit!

> [!Caution]
> `torch==2.10.0` and `cuDNN 9.17.0` are **not** tested...

<hr>

- **Credit:** https://github.com/comfyanonymous/ComfyUI/issues/10758

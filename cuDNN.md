<h3 align="center"><i>10% Speed Up</i></h3>
<p align="right"><sup><b><i>for Free<b><i></sup></p>

#### Prerequisite

0. CUDA Version: **13.0**
    - **RTX 20** or later GPU
    - Driver Version **580** or newer

> You do **not** need to install `CUDA Toolkit`

1. Download [cuDNN 9.16.0](https://developer.nvidia.com/cudnn-downloads)
2. Select `Custom (Advanced)` option, and install the `cu130` version

#### Setup

1. Install `torch==2.9.1+cu130` to the WebUI
2. Go to the `bin` folder of the cuDNN directory
    > **e.g.** `C:\Program Files\NVIDIA\CUDNN\v9.16\bin\13.0`
3. Copy all **8** `.dll` files into the PyTorch library *(override)*
    > **e.g.** `~\sd-webui-forge-classic\venv\Lib\site-packages\torch\lib`
4. ...
5. Profit!

> [!Caution]
> - `cu130` has only been verified on the **Classic** branch; for **Neo** branch, you may need to manually install the dependencies *(**e.g.** Nunchaku)*
> - `cuDNN 9.17.0` is **not** tested

<hr>

- **Credit:** https://github.com/comfyanonymous/ComfyUI/issues/10758

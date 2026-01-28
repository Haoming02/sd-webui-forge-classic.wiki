## Github Desktop

🚧

## Sage Attention

🚧

## Triton

🚧

## Flash Attention

🚧

## Older PyTorch

1. Navigate to the WebUI directory
2. Edit the `webui-user.bat` file
3. Add the following command *(before the `call webui.bat` line)* to specify the older version:

```bash
set TORCH_COMMAND=pip install torch==2.4.1+cu121 torchvision==0.19.1+cu121 --extra-index-url https://download.pytorch.org/whl/cu121
```

## UV

0. Prepare a [System Path](#path)
1. Go to **uv** 's [Releases](https://github.com/astral-sh/uv/releases) page
2. Download the `.zip` file for **x64 Windows**
3. Extract the `uv.exe` to your `System Path` folder
4. Verify by running `uv` in a console
    - Search `cmd`
    - Type in `uv` ; Enter

<p align="center">
<img width=384 src="./assets/tutorials/uv.png">
</p>

## FFmpeg

0. Prepare a [System Path](#path)
1. Go to **FFmpeg** 's [Download Page](https://www.ffmpeg.org/download.html)
2. Click on `Windows builds from gyan.dev`

<p align="center">
<img width=384 src="./assets/tutorials/gyan.png">
</p>

3. Download the **essentials** version of `.7z` file

<p align="center">
<img width=384 src="./assets/tutorials/essential.png">
</p>

4. Extract the **3** `.exe` files inside the `bin` folder to your `System Path` folder
5. Verify by running `ffmpeg` in a console
    - Search `cmd`
    - Type in `ffmpeg` ; Enter

<p align="center">
<img width=384 src="./assets/tutorials/ffmpeg.png">
</p>

## PATH

> `PATH` refers to folders that the system searches for executables, meaning software in those folders can be launched using just the filename instead of the full absolute path

1. Create a new folder
    - **e.g.** `~\Documents\bin`
2. Open **System Properties**
    - Search `env`

<p align="center">
<img width=384 src="./assets/tutorials/env.png">
</p>

3. Open **Environment Variables**

<p align="center">
<img width=384 src="./assets/tutorials/prop.png">
</p>

4. Click on the **Path** entry ; Click **Edit...**

<p align="center">
<img width=384 src="./assets/tutorials/edit.png">
</p>

5. Click **New** ; Paste in the path to the folder

<p align="center">
<img width=384 src="./assets/tutorials/path.png">
</p>

6. Done!

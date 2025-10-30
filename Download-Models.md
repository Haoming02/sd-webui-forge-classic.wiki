<table>
  <tr align="center">
    <th>Architecture</th>
    <th>Checkpoint</th>
    <th>UNet/DiT</th>
    <th>Text Encoder</th>
    <th>VAE</th>
  </tr>
  <tr align="center">
    <td>SD 1.5</td>
    <td>
      <a href="https://civitai.com/models">CivitAI</a>
    </td>
    <td>N/A</td>
    <td>N/A</td>
    <td>
      <a href="https://huggingface.co/stabilityai/sd-vae-ft-mse-original/blob/main/vae-ft-mse-840000-ema-pruned.safetensors">vae-ft-mse-840000</a>
    </td>
  </tr>
  <tr align="center">
    <td>SDXL</td>
    <td>
      <a href="https://civitai.com/models">CivitAI</a>
    </td>
    <td>N/A</td>
    <td>N/A</td>
    <td>
      <a href="https://huggingface.co/madebyollin/sdxl-vae-fp16-fix/blob/main/sdxl_vae.safetensors">sdxl-vae-fp16-fix</a>
    </td>
  </tr>
  <tr align="center">
    <td>Flux-Dev</td>
    <td>
      <a href="https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev-fp8.safetensors">fp8</a>
      <br>
      <a href="https://huggingface.co/lllyasviel/flux1-dev-bnb-nf4/blob/main/flux1-dev-bnb-nf4-v2.safetensors">bnb-nf4-v2</a>
    </td>
    <td>
      <a href="https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev.safetensors">bf16</a>
      <br>
      <a href="https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main">gguf</a>
      <br>
      <a href="https://huggingface.co/nunchaku-tech/nunchaku-flux.1-dev/blob/main/svdq-int4_r32-flux.1-dev.safetensors">nunchaku</a>
    </td>
    <td rowspan="2">
      <a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors">clip_l</a>
      <hr>
      <a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors">t5xxl_fp16</a>
      <br>
      <a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp8_e4m3fn_scaled.safetensors">t5xxl_fp8_scaled</a>
      <br>
      <a href="https://huggingface.co/nunchaku-tech/nunchaku-t5/blob/main/awq-int4-flux.1-t5xxl.safetensors">nunchaku-t5</a>
    </td>
    <td rowspan="2">
      <a href="https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/blob/main/split_files/vae/ae.safetensors">ae</a>
    </td>
  </tr>
  <tr align="center">
    <td>Flux-Kontext</td>
    <td>N/A</td>
    <td>
      <a href="https://huggingface.co/Comfy-Org/flux1-kontext-dev_ComfyUI/blob/main/split_files/diffusion_models/flux1-dev-kontext_fp8_scaled.safetensors">fp8_scaled</a>
      <br>
      <a href="https://huggingface.co/QuantStack/FLUX.1-Kontext-dev-GGUF/tree/main">gguf</a>
      <br>
      <a href="https://huggingface.co/nunchaku-tech/nunchaku-flux.1-kontext-dev/blob/main/svdq-int4_r32-flux.1-kontext-dev.safetensors">nunchaku</a>
    </td>
  </tr>
  <tr align="center">
    <td>Wan 2.2 T2V</td>
    <td>N/A</td>
    <td rowspan="2">
      <a href="https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models">bf16 / fp8_scaled</a>
      <br>
      <a href="https://huggingface.co/QuantStack/Wan2.2-T2V-A14B-GGUF/tree/main">T2V gguf</a>
      <br>
      <a href="https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/tree/main">I2V gguf</a>
    </td>
    <td rowspan="2">
      <a href="https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp16.safetensors">umt5_fp16</a>
      <br>
      <a href="https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors">umt5_fp8_scaled</a>
    </td>
    <td rowspan="2">
      (Wan 2.1) <a href="https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/vae/wan_2.1_vae.safetensors">vae</a>
    </td>
  </tr>
  <tr align="center">
    <td>Wan 2.2 I2V</td>
    <td>N/A</td>
  </tr>
  <tr align="center">
    <td>Qwen-Image</td>
    <td>N/A</td>
    <td>
      <a href="https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_fp8_e4m3fn.safetensors">fp8</a>
      <br>
      <a href="https://huggingface.co/city96/Qwen-Image-gguf/tree/main">gguf</a>
      <br>
      <a href="https://huggingface.co/nunchaku-tech/nunchaku-qwen-image/blob/main/svdq-int4_r32-qwen-image-lightningv1.1-8steps.safetensors">nunchaku</a>
    </td>
    <td rowspan="2">
      <a href="https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors">qwen2.5_fp8_scaled</a>
    </td>
    <td rowspan="2">
      <a href="https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors">vae</a>
    </td>
  </tr>
  <tr align="center">
    <td>Qwen-Image-Edit</td>
    <td>N/A</td>
    <td>
      <a href="https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_2509_fp8_e4m3fn.safetensors">fp8</a>
      <br>
      <a href="https://huggingface.co/QuantStack/Qwen-Image-Edit-2509-GGUF/tree/main">gguf</a>
      <br>
      <a href="https://huggingface.co/nunchaku-tech/nunchaku-qwen-image-edit-2509/blob/main/svdq-int4_r32-qwen-image-edit-2509-lightningv2.0-8steps.safetensors">nunchaku</a>
    </td>
  </tr>
  <tr align="center">
    <td>Lumina-Image-2.0</td>
    <td>
      <a href="https://huggingface.co/neta-art/Neta-Lumina/blob/main/neta-lumina-v1.0-all-in-one.safetensors">Neta-Lumina</a>
      <br>
      <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/NetaYumev35_pretrained_all_in_one.safetensors">NetaYume-Lumina</a>
    </td>
    <td>
      <a href="https://huggingface.co/neta-art/Neta-Lumina/blob/main/Unet/neta-lumina-v1.0.safetensors">Neta-Lumina</a>
      <br>
      <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Unet/v3_5/pretrained/NetaYumev35_pretrained_unet.safetensors">NetaYume-Lumina</a>
    </td>
    <td>
      <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Text_Encoder/gemma_2_2b_fp16.safetensors">gemma2-2b</a>
    </td>
    <td>
      (Flux) <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Vae/vae.safetensors">vae</a>
    </td>
  </tr>
</table>

> [!Note]
> "Checkpoint" already contains all the components<br>If you download a checkpoint, you do **not** need to download the other modules

> [!Tip]
> - Put **Checkpoint** / **UNet** / **DiT** in `~webui\models\Stable-diffusion`
> - Put **Text Encoders** in `~webui\models\text_encoder`
> - Put **VAE** in `~webui\models\VAE`

> [!WARNING]
> Nunchaku version of `Qwen-Image` does **not** support LoRA currently

> [!CAUTION]
> For RTX 50s, download the **fp4** version of Nunchaku models instead

> [!WARNING]
> GGUF version of the `qwen2.5` *(text encoder)* does **not** support `img2img` / `inpaint`

> [!Tip]
> GGUF is always the slowest because it involves dequantization during inference

> [!NOTE]
> `classic` branch only supports **SD1** and **SDXL**

<table>
  <tr align="center">
    <th>Architecture</th>
    <th>Checkpoint</th>
    <th>UNet/DiT</th>
    <th>Text Encoder</th>
    <th>VAE</th>
  </tr>
  <tr align="center">
    <td><b>SD1</b></td>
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
    <td><b>SDXL</b></td>
    <td>
      <a href="https://civitai.com/models">CivitAI</a>
    </td>
    <td>N/A</td>
    <td>N/A</td>
    <td>
      <a href="https://huggingface.co/madebyollin/sdxl-vae-fp16-fix/blob/main/sdxl_vae.safetensors">sdxl-vae-fp16-fix</a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Flux-Dev</b></td>
    <td>
      <ul>
        <li>
          <a href="https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev-fp8.safetensors">fp8</a>
        </li>
        <li>
          <a href="https://huggingface.co/lllyasviel/flux1-dev-bnb-nf4/blob/main/flux1-dev-bnb-nf4-v2.safetensors">bnb-nf4-v2</a>
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          <a href="https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev.safetensors">bf16</a>
        </li>
        <li>
          <a href="https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main">gguf</a>
        </li>
        <li>
          <a href="https://huggingface.co/nunchaku-tech/nunchaku-flux.1-dev/blob/main/svdq-int4_r32-flux.1-dev.safetensors">nunchaku</a>
        </li>
      </ul>
    </td>
    <td rowspan="2">
      <ul>
        <li>
          <a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors">clip_l</a>
        </li>
      </ul>
      <hr>
      <ul>
        <li>
          <a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors">t5xxl_fp16</a>
        </li>
        <li>
          <a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp8_e4m3fn_scaled.safetensors">t5xxl_fp8_scaled</a>
        </li>
        <li>
          <a href="https://huggingface.co/nunchaku-tech/nunchaku-t5/blob/main/awq-int4-flux.1-t5xxl.safetensors">nunchaku-t5</a>
        </li>
      </ul>
    </td>
    <td rowspan="2" align="center">
      <a href="https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/blob/main/split_files/vae/ae.safetensors">ae</a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Flux-Kontext</b></td>
    <td rowspan="5" align="center">N/A</td>
    <td>
      <ul>
        <li>
          <a href="https://huggingface.co/Comfy-Org/flux1-kontext-dev_ComfyUI/blob/main/split_files/diffusion_models/flux1-dev-kontext_fp8_scaled.safetensors">fp8_scaled</a>
        </li>
        <li>
          <a href="https://huggingface.co/QuantStack/FLUX.1-Kontext-dev-GGUF/tree/main">gguf</a>
        </li>
        <li>
          <a href="https://huggingface.co/nunchaku-tech/nunchaku-flux.1-kontext-dev/blob/main/svdq-int4_r32-flux.1-kontext-dev.safetensors">nunchaku</a>
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Wan 2.2 T2V</b></td>
    <td rowspan="2">
      <ul>
        <li>
          <a href="https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models">bf16 / fp8_scaled</a>
        </li>
        <li>
          <a href="https://huggingface.co/QuantStack/Wan2.2-T2V-A14B-GGUF/tree/main">T2V gguf</a>
        </li>
        <li>
          <a href="https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/tree/main">I2V gguf</a>
        </li>
      </ul>
    </td>
    <td rowspan="2">
      <ul>
        <li>
          <a href="https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp16.safetensors">umt5_fp16</a>
        </li>
        <li>
          <a href="https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors">umt5_fp8_scaled</a>
        </li>
      </ul>
    </td>
    <td rowspan="2" align="center">
      <a href="https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/vae/wan_2.1_vae.safetensors">wan_2.1_vae</a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Wan 2.2 I2V</b></td>
  </tr>
  <tr>
    <td align="center"><b>Qwen-Image</b></td>
    <td>
      <ul>
        <li>
          <a href="https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_fp8_e4m3fn.safetensors">fp8</a>
        </li>
        <li>
          <a href="https://huggingface.co/city96/Qwen-Image-gguf/tree/main">gguf</a>
        </li>
        <li>
          <a href="https://huggingface.co/nunchaku-tech/nunchaku-qwen-image/blob/main/svdq-int4_r32-qwen-image-lightningv1.1-8steps.safetensors">nunchaku</a>
        </li>
      </ul>
    </td>
    <td rowspan="2" align="center">
      <a href="https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors">qwen_2.5_vl_7b<br>fp8_scaled</a>
    </td>
    <td rowspan="2" align="center">
      <a href="https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors">qwen_image_vae</a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Qwen-Image-Edit</b></td>
    <td>
      <ul>
        <li>
          <a href="https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_2509_fp8_e4m3fn.safetensors">fp8</a>
        </li>
        <li>
          <a href="https://huggingface.co/QuantStack/Qwen-Image-Edit-2509-GGUF/tree/main">gguf</a>
        </li>
        <li>
          <a href="https://huggingface.co/nunchaku-tech/nunchaku-qwen-image-edit-2509/blob/main/svdq-int4_r32-qwen-image-edit-2509-lightningv2.0-8steps.safetensors">nunchaku</a>
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Lumina-Image-2.0</b></td>
    <td>
      <ul>
        <li>
          <a href="https://huggingface.co/neta-art/Neta-Lumina/blob/main/neta-lumina-v1.0-all-in-one.safetensors">Neta-Lumina</a>
        </li>
        <li>
          <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/NetaYumev35_pretrained_all_in_one.safetensors">NetaYume-Lumina</a>
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          <a href="https://huggingface.co/neta-art/Neta-Lumina/blob/main/Unet/neta-lumina-v1.0.safetensors">Neta-Lumina</a>
        </li>
        <li>
          <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Unet/v3_5/pretrained/NetaYumev35_pretrained_unet.safetensors">NetaYume-Lumina</a>
        </li>
      </ul>
    </td>
    <td align="center">
      <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Text_Encoder/gemma_2_2b_fp16.safetensors">gemma_2_2b<br>fp16</a>
    </td>
    <td align="center">
      (Flux) <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Vae/vae.safetensors">vae</a>
    </td>
  </tr>
  <tr align="center">
    <td><b>Z-Image-Turbo</b></td>
    <td>N/A</td>
    <td>
      <a href="https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/diffusion_models/z_image_turbo_bf16.safetensors">bf16</a>
    </td>
    <td>
      <a href="https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/text_encoders/qwen_3_4b.safetensors">qwen_3_4b</a>
    </td>
    <td>
      (Flux) <a href="https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/vae/ae.safetensors">ae</a>
    </td>
  </tr>
</table>

> [!Note]
> "Checkpoint" already contains all the components<br>If you download a checkpoint, you do **not** need to download the other modules

> [!Tip]
> - Put **Checkpoint** / **UNet** / **DiT** in `~webui\models\Stable-diffusion`
> - Put **Text Encoders** in `~webui\models\text_encoder`
> - Put **VAE** in `~webui\models\VAE`

> [!Important]
> `classic` branch only supports **SD1** and **SDXL**

> [!Warning]
> GGUF versions of the `qwen2.5` *(text encoder)* do **not** support `img2img` / `inpaint`

> [!Caution]
> For Nunchaku, download the **fp4** versions if using RTX 50s; otherwise download the **int4** versions

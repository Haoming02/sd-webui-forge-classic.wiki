<table>
  <tr align="center">
    <th>Architecture</th>
    <th>Diffusion Model</th>
    <th>Text Encoder</th>
    <th>VAE</th>
  </tr>
  <tr align="center">
    <td><b>SD1</b></td>
    <td colspan="2"><a href="https://civitai.com/models">CivitAI</a></td>
    <td><a href="https://huggingface.co/stabilityai/sd-vae-ft-mse-original/blob/main/vae-ft-mse-840000-ema-pruned.safetensors">vae-ft-mse-840000</a></td>
  </tr>
  <tr align="center">
    <td><b>SDXL</b></td>
    <td colspan="2"><a href="https://civitai.com/models">CivitAI</a></td>
    <td><a href="https://huggingface.co/madebyollin/sdxl-vae-fp16-fix/blob/main/sdxl_vae.safetensors">sdxl-vae-fp16-fix</a></td>
  </tr>
  <tr>
    <td align="center"><b>Lumina-Image-2.0</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/neta-art/Neta-Lumina/blob/main/Unet/neta-lumina-v1.0.safetensors">Neta-Lumina</a></li>
        <li><a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Unet/v4/NetaYumev4_unet.safetensors">NetaYume-Lumina</a></li>
      </ul>
    </td>
    <td align="center">
      <p>
        <ins><b>gemma_2_2b</b></ins>
      </p>
      <a href="https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0/blob/main/Text_Encoder/gemma_2_2b_fp16.safetensors">fp16</a>
    </td>
    <td rowspan="5" align="center">
      <p>
        <ins><b>Flux</b></ins>
      </p>
      <a href="https://huggingface.co/Comfy-Org/Lumina-Image-2/blob/main/split_files/vae/ae.safetensors">ae</a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Flux-Dev</b></td>
    <td align="center">
      <a href="https://huggingface.co/Comfy-Org/Flux-1-Krea-Dev/blob/main/split_files/diffusion_models/flux1-krea-dev_fp8_scaled.safetensors">fp8_scaled</a>
    </td>
    <td rowspan="2">
      <ul>
        <li><a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors">clip_l</a></li>
      </ul>
      <p align="center">
        <ins><b>t5xxl</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors">fp16</a></li>
        <li><a href="https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp8_e4m3fn_scaled.safetensors">fp8_scaled</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Flux-Kontext</b></td>
    <td align="center">
      <a href="https://huggingface.co/Comfy-Org/Flux-1-Kontext-Dev/blob/main/split_files/diffusion_models/flux1-dev-kontext_fp8_scaled.safetensors">fp8_scaled</a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Z-Image</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Z-Image/blob/main/split_files/diffusion_models/z_image_bf16.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Z-Image/blob/main/split_files/diffusion_models/z_image_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
    <td rowspan="3">
      <p align="center">
        <ins><b>qwen_3_4b</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Z-Image-Turbo/blob/main/split_files/text_encoders/qwen_3_4b.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Z-Image-Turbo/blob/main/split_files/text_encoders/qwen_3_4b_fp8_mixed.safetensors">fp8_mixed</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Z-Image-Turbo</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Z-Image-Turbo/blob/main/split_files/diffusion_models/z_image_turbo_bf16.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Z-Image-Turbo/blob/main/split_files/diffusion_models/z_image_turbo_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Flux.2-Klein 4B</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/black-forest-labs/FLUX.2-klein-4B/blob/main/flux-2-klein-4b.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/black-forest-labs/FLUX.2-klein-4b-fp8/blob/main/flux-2-klein-4b-fp8.safetensors">fp8_scaled</a></li>
      </ul>
    </td>
    <td rowspan="3">
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/blob/main/split_files/vae/flux2-vae.safetensors">flux2-vae</a></li>
        <li><a href="https://huggingface.co/black-forest-labs/FLUX.2-small-decoder/blob/main/full_encoder_small_decoder.safetensors">small_decoder</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Flux.2-Klein 9B</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/black-forest-labs/FLUX.2-klein-9B">bf16</a></li>
        <li><a href="https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-fp8">fp8_scaled</a></li>
      </ul>
    </td>
    <td>
      <p align="center">
        <ins><b>qwen_3_8b</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/blob/main/split_files/text_encoders/qwen_3_8b.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/blob/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors">fp8mixed</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Moss-Image</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/MOSS-Image/blob/main/diffusion_models/moss_image_sft_bf16.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/MOSS-Image/blob/main/diffusion_models/moss_image_sft_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
    <td>
      <p align="center">
        <ins><b>qwen3.5_9b</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/MOSS-Image/blob/main/text_encoders/qwen3.5_9b_bf16.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/MOSS-Image/blob/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Wan 2.2 T2V</b></td>
    <td>
      <ul>
        <li>
          <b>[HN]</b>
          <a href="https://huggingface.co/Comfy-Org/Wan-2.2/blob/main/split_files/diffusion_models/wan2.2_t2v_high_noise_14B_fp8_scaled.safetensors">fp8_scaled</a>
        </li>
        <li><b>[LN]</b> <a href="https://huggingface.co/Comfy-Org/Wan-2.2/blob/main/split_files/diffusion_models/wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors">fp8_scaled</a></li>
      </ul>
    </td>
    <td rowspan="2">
      <p align="center">
        <ins><b>umt5_xxl</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Wan-2.1/blob/main/split_files/text_encoders/umt5_xxl_fp16.safetensors">fp16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Wan-2.1/blob/main/split_files/text_encoders/umt5_xxl_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
    <td rowspan="2" align="center"><a href="https://huggingface.co/Comfy-Org/Wan-2.1/blob/main/split_files/vae/wan_2.1_vae.safetensors">wan_2.1_vae</a></td>
  </tr>
  <tr>
    <td align="center"><b>Wan 2.2 I2V</b></td>
    <td>
      <ul>
        <li>
          <b>[HN]</b>
          <a href="https://huggingface.co/Comfy-Org/Wan-2.2/blob/main/split_files/diffusion_models/wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors">fp8_scaled</a>
        </li>
        <li><b>[LN]</b> <a href="https://huggingface.co/Comfy-Org/Wan-2.2/blob/main/split_files/diffusion_models/wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors">fp8_scaled</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Qwen-Image</b></td>
    <td align="center">
      <a href="https://huggingface.co/Comfy-Org/Qwen-Image/blob/main/split_files/diffusion_models/qwen_image_2512_fp8_e4m3fn.safetensors">fp8</a>
    </td>
    <td rowspan="2">
      <p align="center">
        <ins><b>qwen_2.5_vl_7b</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Qwen-Image/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors">fp8_scaled</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Qwen-Image/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_nvfp4.safetensors">nvfp4</a></li>
      </ul>
    </td>
    <td rowspan="4">
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Qwen-Image/blob/main/split_files/vae/qwen_image_vae.safetensors">qwen_image_vae</a></li>
        <li><a href="https://huggingface.co/Anzhc/Qwen2D-VAE/blob/main/Qwen2D_VAE.safetensors">Qwen2D-VAE</a></li>
        <li><a href="https://huggingface.co/Anzhc/Qwen2D-Anime-VAE/blob/main/Qwen2D-Anime-dense-440k_ema_epoch_1.safetensors">Qwen2D-Anime-VAE</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Qwen-Image-Edit</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Qwen-Image-Edit/blob/main/split_files/diffusion_models/qwen_image_edit_2511_fp8mixed.safetensors">fp8mixed</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Qwen-Image-Edit/blob/main/split_files/diffusion_models/qwen_image_edit_2511_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Anima</b></td>
    <td align="center"><a href="https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/diffusion_models/anima-base-v1.0.safetensors">bf16</a></td>
    <td align="center">
      <p>
        <ins><b>qwen_3_0.6b</b></ins>
      </p>
      <a href="https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/text_encoders/qwen_3_06b_base.safetensors">bf16</a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Krea2</b></td>
    <td>
      <ul>
        <li><b>[Turbo]</b> <a href="https://huggingface.co/Comfy-Org/Krea-2/blob/main/diffusion_models/krea2_turbo_fp8_scaled.safetensors">fp8_scaled</a></li>
        <li><b>[Turbo]</b> <a href="https://huggingface.co/Comfy-Org/Krea-2/blob/main/diffusion_models/krea2_turbo_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
    <td>
      <p align="center">
        <ins><b>qwen3vl_4b</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Krea-2/blob/main/text_encoders/qwen3vl_4b_fp8_scaled.safetensors">fp8_scaled</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Krea-2/blob/main/text_encoders/qwen3vl_4b_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Qwen-Image-2.1</b></td>
    <td>
      <ul>
        <li><b>[Turbo]</b> <a href="https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/diffusion_models/qwen_image_2.1_turbo_bf16.safetensors">bf16</a></li>
        <li><b>[Turbo]</b> <a href="https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors">int8_convrot</a></li>
      </ul>
    </td>
    <td>
      <p align="center">
        <ins><b>qwen3vl_8b</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors">int8_convrot</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/text_encoders/qwen3vl_8b_w4a8.safetensors">w4a8</a></li>
      </ul>
    </td>
    <td align="center"><a href="https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/vae/qwen_image_2.1_vae_bf16.safetensors">qwen_image_2.1_vae</a></td>
  </tr>
  <tr>
    <td align="center"><b>PiD</b></td>
    <td>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/PixelDiT/tree/main/diffusion_models">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/PixelDiT/tree/main/diffusion_models">int8_convrot</a></li>
      </ul>
    </td>
    <td>
      <p align="center">
        <ins><b>gemma_2_2b_it</b></ins>
      </p>
      <ul>
        <li><a href="https://huggingface.co/Comfy-Org/PixelDiT/blob/main/text_encoders/gemma_2_2b_it_elm_bf16.safetensors">bf16</a></li>
        <li><a href="https://huggingface.co/Comfy-Org/PixelDiT/blob/main/text_encoders/gemma_2_2b_it_elm_fp8_scaled.safetensors">fp8_scaled</a></li>
      </ul>
    </td>
    <td>
      <p align="center">
        <b>Model Dependent</b>
      </p>
    </td>
  </tr>
</table>

> [!Tip]
> - Put **Checkpoint** / **UNet** / **DiT** in `~webui\models\Stable-diffusion`
> - Put **Text Encoders** in `~webui\models\text_encoder`
> - Put **VAE** in `~webui\models\VAE`

> [!Important]
> To use the **GGUF** version of VL models for `img2img`, you need to download and select the `mmproj` file too

> [!Note]
> 無法造訪抱臉 (huggingface.co) 的用戶，請前往魔搭 (modelscope.cn) 尋找相同模型

> [!Warning]
> **Nunchaku** and **GGUF** formats are not recommended...

> [!Caution]
> Only the [repackaged](https://huggingface.co/Comfy-Org/models) models are officially supported ; third-party models are not guaranteed to work

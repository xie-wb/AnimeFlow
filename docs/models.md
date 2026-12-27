# 按工作台选模型

第一次做豆包连接检查可以跳过这整页。仅在使用对应生成或增强功能时准备所需文件。以下清单取自 AF11.16 随附资料。远端文件和访问条件可能变化，下载前核对版本、磁盘可用空间和上游许可。

## H3 视频

本机先准备可用的 ComfyUI、节点和对应硬件。用的是已经配好的云端实例时，先检查远端环境，能复用就不用重复下载。

当前配套为 Ref2VA pruned FP8 scaled，以下 **四个文件** 合计约 39.54 GiB。这是文件占用空间，不能据此推算显存要求。

| 用途 | 模型根目录下的相对位置 | 上游 |
| --- | --- | --- |
| H3 视频模型 | `diffusion_models/minimax_h3_ref2va_pruned_fp8_scaled.safetensors` | [文件页](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/diffusion_models) |
| H3 文本编码器 | `text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | [文件页](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/text_encoders) |
| H3 视频 VAE | `vae/minimax_h3_video_vae_fp16.safetensors` | [文件页](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) |
| H3 音频 VAE | `vae/minimax_h3_audio_vae_fp32.safetensors` | [文件页](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) |

放好后，在「本地服务状态 → 本机 ComfyUI → 运行目录设置」选择包含上述子目录的 H3 模型根目录。应用位置后按提示重开，在视频工作台检查并选择实际列出的型号。首轮可保持普通模式与加速关闭。

## SeedVR2 画面增强

下列两份合计约 3.69 GiB。

| 用途 | 模型根目录下的相对位置 | 上游 |
| --- | --- | --- |
| SeedVR2 主模型 | `diffusion_models/seedvr2_3b_int8_convrot.safetensors` | [文件页](https://huggingface.co/Comfy-Org/SeedVR2/tree/main/diffusion_models) |
| SeedVR2 VAE | `vae/seedvr2_ema_vae_fp16.safetensors` | [文件页](https://huggingface.co/Comfy-Org/SeedVR2/tree/main/vae) |

定位包含这两个子目录的根目录，完成核验并应用。端口和 ComfyUI 的实际运行值保持一致。2K 工作台使用 SeedVR2 时可选择软件视频或导入本地视频。

## 图片、声音与音乐

- **图片**　[SDXL base](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main) 的 `sd_xl_base_1.0.safetensors` 或 [RealVisXL V5.0](https://huggingface.co/SG161222/RealVisXL_V5.0/tree/main) 的 `RealVisXL_V5.0_fp16.safetensors`。使用 ComfyUI 的 `models/checkpoints` 或已映射目录。
- **声音**　[Qwen3-TTS-12Hz-1.7B-VoiceDesign](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign/tree/main)。下载完整目录，保留配置、分词器、分片与 `speech_tokenizer`。设置模型目录和对应的独立 Python 环境，在声音工作台启动后台并检查。
- **音乐**　[MiniMax Music 3](https://huggingface.co/Comfy-Org/MiniMax-Music-3/tree/main)。按工作台实际的模型目录设置定位下面三份文件，核验通过后再检查输入。

```text
diffusion_models/minimax_music3_dit_int8_convrot.safetensors
text_encoders/minimax_music3_text_encoder_pruned_int8_convrot.safetensors
vae/minimax_music3_dav.safetensors
```

## 可选的 H3 LoRA

按需要单独选择。加速 LoRA 互斥，仍要保留上面四个主要文件。用自选 LoRA 目录时将对应文件放到所选目录下，进视频工作台选择后重新检查本次输入。

| 用途 | 模型根目录下的相对位置 | 上游 |
| --- | --- | --- |
| Larry 加速 | `loras/minimax_h3_turbo_v4_step600_ema.safetensors` | [文件页](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/tree/main) |
| Ref2V 8 步加速 | `loras/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors` | [文件页](https://huggingface.co/lightx2v/Minimax-h3-Turbo/tree/main) |
| Ref2V 4 步加速 | `loras/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors` | [文件页](https://huggingface.co/lightx2v/Minimax-h3-Turbo/tree/main) |
| 人物写实 | `loras/h3-realism-people-t2v-i2v-r2v.safetensors` | [文件页](https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA/tree/main) |
| 镜头运动 | `loras/camera_motion_h3_lora_v1_3000_pruned.safetensors` | [文件页](https://huggingface.co/Jojocodex/minimax-h3-Camera-Motion-lora/tree/main) |
| 空间物理 | `loras/wushu_spatial_physics_clean_3000_pruned.safetensors` | [文件页](https://huggingface.co/Jojocodex/minimax-h3-spatial-physics-lora/tree/main) |

## 已经下载却识别不到

1. 看文件大小、后缀和层级。保留原文件名。下载未完成的临时文件和 Git LFS 指针都不能当权重。
2. 核对实际运行的 ComfyUI、端口和本次选的目录。图像和视频的模型目录可能不同。
3. 再核对节点、精度和版本。换路径后按界面完成完整核验并应用。正在运行的任务结束后再重开相关程序。
4. 只有工作台能识别目标模型、节点和输入，才继续下一步。云端要另看实例与执行服务状态。

[本机与云端设置](setup.md) · [豆包连接](doubao.md) · [返回首页](../README.md)

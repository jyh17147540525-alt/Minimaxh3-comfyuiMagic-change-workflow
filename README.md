# MinimaxH3 ComfyUI Magic-change Workflow

An end-to-end MiniMax H3 video generation canvas workflow for ComfyUI — from prompt to final video in a single canvas.

## Overview

- **Nodes**: 52 nodes / 61 links (complete version, no muted / bypassed nodes)
- **Workflow file**: `画布工作流_全流程.json` (id: canvas-full)
- **ComfyUI version**: 0.31.0+

## Pipeline

```
① Prompt optimization (Qwen3-8B + H3 official prompt spec)
   → ② Flux2 keyframe generation (Klein 9B fp8, first frame)
   → ③ 3D director block (box scene SceneNode + acting ActingNode + camera DirectingNode + Load3D static model)
   → ④ Video generation (MiniMax H3 Director FL2VA multimodal + native Ref2VA)
   → ⑤ Post-processing (RealESRGAN 4x upscale + RIFE 2x frame interpolation)
   → ⑥ Audio/video mux & save
```

## Required models

| Purpose | Model |
|---|---|
| Video generation | `minimax_h3_fl2va_pruned_int8_convrot.safetensors` |
| Video generation (reference-to-video) | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` |
| H3 text encoding | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` (or the int8 variant) |
| Prompt optimization / Flux encoding | `qwen_3_8b_fp8mixed.safetensors` |
| Image generation | `flux-2-klein-9b-fp8.safetensors` |
| VAE | H3 video/audio VAE + Flux VAE |
| Upscale / interpolation | `RealESRGAN_x4plus.pth` + `rife49.pth` |

## Required custom nodes

- `ComfyUI_MiniMaxH3_Director` (director console)
- `ComfyUI-scene-camera-action` (3D box scene / acting / camera; run `npm install && npm run build`)
- `comfyui-kjnodes` (acceleration nodes)

## Hardware

**24 GB VRAM recommended.** On 16 GB VRAM, launch with `--reserve-vram 2` to let dynamic VRAM auto-offload (works, but slower).

## Usage

1. Drag `画布工作流_全流程.json` onto the ComfyUI canvas, or place it under `ComfyUI/user/default/workflows/` and open it via "Workflow → Open".
2. Type your description in the "用户原始提示词" (user prompt) node; run prompt optimization first and review.
3. Generate keyframe → arrange boxes / record acting / adjust camera in the 3D director block → run video generation → post-process to final video.

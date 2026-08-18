# MinimaxH3 ComfyUI Magic-change Workflow

MiniMax H3 全流程视频生成画布工作流（ComfyUI），一条画布从提示词到成片。

## 概览

- **节点**：52 节点 / 61 连线（完整版，无任何 muted / bypass）
- **工作流文件**：`画布工作流_全流程.json`（id: canvas-full）
- **ComfyUI 版本**：0.31.0+

## 流水线

```
① 提示词优化（Qwen3-8B + H3 官方提示词规范）
   → ② Flux2 出设定图（Klein 9B fp8，首帧）
   → ③ 3D 导演区（方块场景 SceneNode + 走位 ActingNode + 运镜 DirectingNode + Load3D 静态建模）
   → ④ 视频生成（MiniMax H3 导演台 FL2VA 多模态 + 原生 Ref2VA）
   → ⑤ 后处理（RealESRGAN 4x 超分 + RIFE 2x 补帧）
   → ⑥ 音视频合成保存
```

## 依赖模型

| 用途 | 模型 |
|---|---|
| 视频生成 | `minimax_h3_fl2va_pruned_int8_convrot.safetensors` |
| 视频生成(参考主体) | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` |
| H3 文本编码 | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`（或 int8 版） |
| 提示词优化 / Flux 编码 | `qwen_3_8b_fp8mixed.safetensors` |
| 图像生成 | `flux-2-klein-9b-fp8.safetensors` |
| VAE | H3 视频/音频 VAE + Flux VAE |
| 超分 / 补帧 | `RealESRGAN_x4plus.pth` + `rife49.pth` |

## 依赖节点包

- `ComfyUI_MiniMaxH3_Director`（导演台）
- `ComfyUI-scene-camera-action`（3D 方块场景 / 走位 / 运镜，需 `npm install && npm run build`）
- `comfyui-kjnodes`（加速节点）

## 硬件要求

推荐 **24GB 显存**。16GB 显存需配合 `--reserve-vram 2` 让动态 VRAM 自动 offload（能跑但较慢）。

## 使用

1. 把 `画布工作流_全流程.json` 拖入 ComfyUI 画布，或放到 `ComfyUI/user/default/workflows/` 后从「工作流 → 打开」加载。
2. 在「用户原始提示词」节点输入描述，先跑提示词优化审阅。
3. 出设定图 → 3D 导演区摆方块/录走位/调运镜 → 跑视频生成 → 后处理出片。

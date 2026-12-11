# ONNX 模型接入说明

本项目**未把 ONNX 模型文件入库**（两个模型合计约 6 MB）。工具《流光塑世 · 车牌清晰化.html》本身是单文件、纯本地运行，算法预处理与清晰化流程不依赖模型即可使用；AI 检测与 OCR 为可选增强环节，按本文准备模型文件即可启用。

## 需要的模型

| 文件 | 用途 | 大小 | 相对路径 |
|---|---|---|---|
| `plate_detect.onnx` | 车牌检测（定位画面中的号牌区域） | 约 5.4 MB | `models/plate_detect.onnx` |
| `plate_rec_color.onnx` | 号牌字符与颜色识别 | 约 0.7 MB | `models/plate_rec_color.onnx` |

## 放置方式

1. 从可信来源获取上述两个 ONNX 文件（模型版权与许可归各自作者所有）。
2. 在本仓库根目录创建 `models/` 文件夹，把两个文件放进去：

   ```
   plate-render-rules/
   └── models/
       ├── plate_detect.onnx
       └── plate_rec_color.onnx
   ```

3. 用浏览器打开 `tools/流光塑世-车牌清晰化.html`，在工具的模型配置区分别选择/加载这两个文件即可。`models/` 目录已被 `.gitignore` 忽略，不会误提交。

## 离线运行时

工具已内嵌 **ONNX Runtime Web 1.19.2**：

- `ort.min.js` 以独立 script 内嵌，wasm 的 `.mjs`/`.wasm` 转为 Blob URL 赋给 `ort.env.wasm.wasmPaths`；
- 无外部 CDN 依赖，双击 HTML 文件即可在本地浏览器运行；
- 已设置 `ort.env.wasm.numThreads = 1` 以兼容 file:// 协议下的浏览器限制。

## 常见问题

- **预览面板报 `Failed to fetch`**：这是沙箱环境对 WASM 的限制，前端无法绕过。请用本地浏览器直接打开 HTML 文件。
- **模型加载后形状不匹配**：在工具里手动把模型的"输入尺寸"设为模型要求值（检测模型与识别模型尺寸不同）。
- **无模型也能用吗**：能。导入、框选、算法预处理、清晰化调节、导出等流程不依赖 ONNX；只有 AI 检测/OCR 环节需要模型。

##许可提示

模型文件如有独立许可证，请遵循其原始许可；本项目不对第三方模型作任何授权承诺。

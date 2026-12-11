# 发布说明 · v1.0.0

## 版本信息

- 版本：v1.0.0（首次公开发布）
- 规则基准：2026-12-11 21:37 总定稿盖章
- 许可证：MIT
- 内容：规则文档 + 验收样图 + 字形源数据 + 单文件工具（**不含 ONNX 模型**）

## 发布包概览

| 项目 | 数值 |
|---|---|
| 文件总数 | 84（含本文件与 CHECKSUMS.md） |
| 总体积 | 约 56.4 MB |
| 号牌类型 | 17 类（18 项） |
| 图片总数 | 66 张（54 张渲染验收图 + 7 张真实实拍 + 3 张号牌单图 + 2 张尺寸示意图） |
| 规则文档 | 中文定稿基准 + 英文摘要 + GA36 尺寸示意图 2 张 |
| 单文件工具 | 1 个（约 15.8 MB，内嵌离线运行时） |

## 上传到 GitHub 的步骤

1. 在 GitHub 新建一个仓库，建议名称 `plate-render-rules`，描述填「中国汽车号牌渲染规则资料」，选择 Public、不要勾选初始化 README（本地已有）。
2. 把本目录（`D:/WorkBuddy/plate-render-rules`）内的**全部内容**复制到你的 `Desktop/github` 文件夹（或直接从本目录初始化 git）。
3. 在本目录执行：

   ```bash
   git init
   git add .
   git commit -m "Release v1.0.0: 号牌渲染规则与清晰化工具资料"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/plate-render-rules.git
   git push -u origin main
   ```

4. 上传后在 GitHub 仓库页核对文件数（84）与总览图是否正常显示。可用 `CHECKSUMS.md` 逐项核对文件完整性。

## 提交前检查清单

- [x] README.md：项目介绍、17 类号牌一览、快速开始、合规声明
- [x] LICENSE：MIT
- [x] docs/：中文定稿规则、英文摘要、模型接入说明
- [x] data/：三组字形源数据 HTML
- [x] tools/：单文件离线工具
- [x] gallery/：54 张渲染验收图 + 7 张真实实拍 + 3 张号牌单图，分 9 类 + 索引
- [x] docs/dimensions/：2 张 GA36 尺寸示意图 + 说明
- [x] CHANGELOG.md / CONTRIBUTING.md / SECURITY.md
- [x] CHECKSUMS.md：83 个文件的 MD5（除自身）
- [x] 无 `.bak` 备份、无 `.onnx` 模型、无临时文件
- [x] README 内相对链接全部有效

## 注意事项

- 桌面 `github` 文件夹里那份 `全类型号牌-总定稿完整图.png` 与本仓库 `gallery/overview/` 中的是同一份（MD5 `3647515aa3e871b19c8bd322a1bcfc5c`）。若你从桌面文件夹上传，注意不要重复放置。
- 模型文件未入库，使用者需按 `docs/MODELS.md` 自行准备。
- 字形源数据版权归原始作者所有，详见 README 与 SECURITY.md。

## 后续维护

- 规则参数变更需同步：中文规则文档 → 英文摘要 → 验收图 → CHANGELOG → CHECKSUMS.md。
- 重算校验和：在仓库根目录运行生成脚本或按 `CHECKSUMS.md` 格式更新对应条目。

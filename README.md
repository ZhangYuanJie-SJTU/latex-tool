# LaTeXtool

**面向科研人员的离线公式识别与转换工具箱。**

截图 / 手写 / 图片 → LaTeX → 一键插入 WPS / Word 成为可编辑的原生公式。模型在本机运行，论文不上传云端。

## 能做什么

- 截图框选公式，热键 `Ctrl+Alt+L`
- 手写板识别
- 上传图片 / 拖放 / 剪贴板粘贴
- 导出 LaTeX、MathML、SVG、PNG、TXT
- 直接插入 WPS / Word（OMML 原生公式）
- 批量识别文件夹 → CSV / JSONL
- 最近 10 条历史，可载入、复制、删除

## 免费与 Pro

Free 每天 30 次识别，全部导出与插入功能可用。Pro 不限次数、支持批量识别，¥6.30/月起。

支持与授权：**https://afdian.com/a/zhang54zyj**

## 下载

Windows 10/11 便携版见 [Releases](https://github.com/ZhangYuanJie-SJTU/latex-tool/releases/latest)。

## 技术架构

自研 PySide6 外壳通过 JSONL 子进程调用离线识别引擎；渲染用 Node + MathJax，文档插入用 pywin32 COM。引擎与模型按各自原许可证分发，详见 `docs/合规说明.md`。

## 相关

- 创作者主页：https://github.com/ZhangYuanJie-SJTU
- 爱发电：https://afdian.com/a/zhang54zyj

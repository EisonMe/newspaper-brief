# newspaper-brief

OpenClaw 用的移动端报纸风简报图片技能。

[English README](README.md)

![newspaper-brief 演示图](assets/demo.png)

## 这是什么

`newspaper-brief` 可以把原始内容或现成摘要，整理成更适合手机阅读的“报纸风 / 简报风”长图。

支持两种典型流程：
- 原文 / 聊天记录 / 笔记 / 链接摘要 → 先提炼 → 再排版出图
- 已有摘要 / 要点 / 提纲 → 直接排版出图

内置中文触发词：
- `报纸模式`
- `做成报纸图`
- `按报纸样式输出`

## 仓库内容

- `SKILL.md` - OpenClaw 技能定义
- `scripts/render_newspaper.py` - 将 JSON 输入渲染成 HTML，并可继续导出 PNG
- `examples/ai-interface-sample.json` - 示例输入
- `assets/demo.png` - 演示效果图

## 快速开始

渲染示例 HTML + PNG：

```bash
python scripts/render_newspaper.py \
  --input examples/ai-interface-sample.json \
  --html demo.html \
  --normalized demo.normalized.json \
  --png demo.png
```

脚本会尝试调用本机的 Edge / Chrome 进行无头截图导出。

## 1.1 更新了什么

- 从死板双栏改成更像报纸的“右侧窄栏 + 正文绕排”布局
- 右栏结束后，正文会继续自动吃满下面空间
- 分隔线会感知右侧窄栏，不再视觉上穿进侧栏
- 标题默认优先重写成更短、更像报纸的标题，而不是用省略号硬截断
- 标题的两行控制、字号节奏和整体版心都做了优化
- 导出后会自动裁掉底部多余空白

## 说明

- 当前版本以 *移动端长图* 为优先目标
- 使用链路为：结构化内容 → HTML/CSS → 浏览器截图 → PNG
- 适合 Telegram、微信群摘要图、研究简报、日报、周报、会议纪要等场景

## License

MIT

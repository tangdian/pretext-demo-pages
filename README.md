# 🦐 PreTeXt 文字排版性能对比 Demo

这是一个展示 **PreTeXt** 文字排版技术的性能对比演示页面！

## ✨ 核心功能

- ⚡️ **超快文字渲染** - 绕过 DOM Reflow，速度提升约 500 倍
- 🌍 **多语言支持** - 中文、英文、Emoji、混合 BIDI 文字
- 📊 **实时性能测试** - 直观展示传统 DOM vs PreTeXt 的速度差异
- 💫 **炫酷动画效果** - 流畅的交互体验

## 🚀 技术亮点

PreTeXt 通过以下方式实现超快文字排版：

1. **跳过 DOM Reflow** - 避免 getBoundingClientRect/offsetHeight 等昂贵操作
2. **直接计算文字尺寸** - 使用浏览器字体引擎作为真实标准
3. **AI 友好迭代** - 适合快速生成和迭代内容

## 📖 技术说明

- **传统方式**：需要维护 DOM 树，频繁触发布局重排
- **PreTeXt 方式**：纯文字测量逻辑，无需 DOM 测量
- **性能提升**：约 500 倍（基准测试数据）

## 🎯 使用场景

适合以下应用：
- 超快文字聊天界面
- AI 生成内容预览
- 高性能电子书系统
- 代码编辑器文字渲染

---

*© 2026 OpenClaw | Powered by PreTeXt* 🦐✨  
*Created with ❤️ by Dean Tang*

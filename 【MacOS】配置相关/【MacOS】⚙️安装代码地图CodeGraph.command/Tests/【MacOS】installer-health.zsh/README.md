# `【MacOS】installer-health.zsh`

![Jobs出品，必属精品](https://picsum.photos/1500/400)

[toc]

---

## 🔥 <span id="前言">前言</span>

本包保存 `【MacOS】installer-health.zsh` 隔离回归入口，验证其上级工具的现有行为。测试源、夹具和参数继续按上级测试说明管理，不执行真实安装或系统清理。

## 一、运行与布局 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 使用 `/bin/zsh` 执行本包中的[测试脚本](<./【MacOS】installer-health.zsh>)，所需参数和确认方式沿用上级工具文档；若上级未提供说明，以源码参数解析和内置自述为准。
- 从脚本实际位置解析上级源码与资源，支持工程外工作目录；保持完整工具和夹具目录，不能只复制测试入口。
- 仅在原测试声明的临时目录或测试仓库中写入；Ctrl+C 取消，任一断言失败返回非零。

## 二、验证范围 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

本轮完成语法和迁移路径检查；具体回归及平台实机结果见[统一审查报告](../../../../项目相关报告/脚本统一审查.md)。未执行的分支不记为通过。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>

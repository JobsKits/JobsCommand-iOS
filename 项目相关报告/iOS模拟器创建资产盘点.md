# iOS 模拟器创建资产盘点

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、入口与行为](#jobs-toc-heading-2)
- [二、入口差异与验证](#jobs-toc-heading-3)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

本表覆盖[双击初始化 iOS 模拟器](../【MacOS】其他/【MacOS】📱双击初始化iOS模拟器.command/README.md)的命名与创建流程，核对日期为 2026-12-13。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、入口与行为 <a href="#前言">🔼</a> <a href="#🔚">🔽</a></span><!-- jobs-toc:heading-end -->

| 环节 | 行为、默认值及生命周期 | [源码](../【MacOS】其他/【MacOS】📱双击初始化iOS模拟器.command/【MacOS】📱双击初始化iOS模拟器.command) |
| --- | --- | --- |
| 进入脚本 | 双击后先显示自述并等待授权。强制关闭现有模拟器仍需要输入 `YES`。`--check` 和 `--help` 不创建设备。 | `show_script_intro_and_wait`、`run_initialization_requested_action` |
| 选择型号与系统 | 先选设备型号，再选本机可用的系统版本。命名时按 `←` 返回系统列表，保留当前型号。 | `sim_select_combination`、`sim_interactive_loop` |
| 默认名 | 名称为空时采用屏幕上的 `型号名@年.月.日 时:分:秒-进程号`。创建前再查已有设备，默认名冲突时自动追加序号。 | `sim_prepare_unique_name`、`sim_data` |
| 自定义名 | 输入名称并回车后立即创建。重名、仅含空白、含控制字符或以连字符开头时重新输入。取消或读到 EOF 时不创建。 | `jobs_simulator_read_name`、`sim_choose_name`、`sim_review_combination` |
| 写入与启动 | 单次选择只提交一次创建请求。系统保存设备名，运行日志记录名称和 UDID。脚本下次启动会重新生成默认名。启动失败保留设备。 | `sim_create_and_boot` |

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、入口差异与验证 <a href="#前言">🔼</a> <a href="#🔚">🔽</a></span><!-- jobs-toc:heading-end -->

- [Flutter 的 MacOS 双击入口](../../JobsCommand@Flutter/Flutter@MacOS/【MacOS】运行/【MacOS】📱双击初始化iOS模拟器.command/README.md)与本入口脚本逐字节一致。从同目录的 Flutter 运行脚本进入时，`sim_publish_created_device` 在设备启动完成后写入一次性回执，运行脚本按 UDID 查询清单，随后清除回执。
- 两份脚本均通过 `zsh -n` 和隔离验证。测试用模拟设备列表替代 Xcode，实际执行脚本内的名称去重逻辑，检查默认名、自定义名、非法与重名重试、EOF 取消。
- 本轮未运行真实设备的清场、创建和启动，实际 Xcode 与 Simulator 联动待核。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>

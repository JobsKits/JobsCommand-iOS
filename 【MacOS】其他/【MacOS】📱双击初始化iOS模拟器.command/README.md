# `【MacOS】📱双击初始化iOS模拟器.command`

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [一、适用场景](#jobs-toc-heading-2)
- [二、脚本信息](#jobs-toc-heading-3)
- [三、运行方式](#jobs-toc-heading-4)
- [四、执行流程](#jobs-toc-heading-5)
- [五、交互规则](#jobs-toc-heading-6)
- [六、执行前检查](#jobs-toc-heading-7)
- [七、流程图](#jobs-toc-heading-8)
- [八、常见问题](#jobs-toc-heading-9)
- [九、风险边界](#jobs-toc-heading-10)

</details>
<!-- jobs-toc:end -->

---

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 <font id=前言>前言</font></span><!-- jobs-toc:heading-end -->

> 这是一份双击脚本外部 README，面向运行前阅读；脚本运行后还会打印内置自述并等待确认，README 不替代脚本自身的防误触提示。

- 本脚本用于在 [**macOS**](https://www.apple.com/macos/) 上先选择完整 iPhone / iPad 型号，再选择已安装 iOS Runtime，创建并启动一个新的 iOS 模拟器。
- 脚本依赖 [**Xcode**](https://developer.apple.com/xcode) / `xcrun simctl` 提供的模拟器环境，并使用 [**fzf**](https://formulae.brew.sh/formula/fzf) 完成交互选择。
- 脚本会自检 [**Homebrew**](https://brew.sh/) 和 `fzf`。如果未安装会尝试安装；如果已安装，更新 / 升级类动作默认回车跳过，输入任意字符后回车才执行。
- 脚本默认不会无差别关闭正在使用的模拟器。只有用户明确输入 `YES`，才会执行 `shutdown all` / `quit` / `pkill` 这类强制清场动作。

| 入口 | 实际行为 |
| --- | --- |
| 双击或无参数运行 | 自述确认 → 原有清场与依赖自检 → 完整机型 → 可用系统 → 输入名称或回车采用默认名 → 创建并启动 |
| `--help` / `-h` | 显示帮助，不探测工具链、不写日志、不清场或安装 |
| `--check` | 只读检查当前 Xcode、模拟器界面、完整机型、可搭配 / 无可搭配机型数量、每个可用系统支持的机型数及推荐组合，不创建或启动设备 |
| 桌面右键“新建 iOS 模拟器” | 嵌入同一核心，保留原有设备与调试会话，跳过本入口的清场及依赖安装 |

双击入口与[右键模拟器功能](<../../../OS@Extension/MacOS@Extension/【MacOS】新建 iOS 模拟器/README.md>)共用机型兼容性和默认名称规则，均可独立运行。双击入口保留首屏授权、清场和依赖检查，选好系统后可自定义名称。桌面独立入口仍按自身菜单确认创建。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、适用场景 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 需要快速创建一个指定 iPhone / iPad 型号 + 指定 iOS 版本组合的新模拟器。
- 需要避免手动打开 `Devices and Simulators` 后逐项选择设备类型和 Runtime。
- 需要在 iOS 调试前准备一个干净、命名清楚的新模拟器。
- 需要温和处理没有 Booted 设备但 `Simulator.app` 仍残留的假后台状态。

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、脚本信息 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

| 项目 | 说明 |
| --- | --- |
| 脚本名称 | `【MacOS】📱双击初始化iOS模拟器.command` |
| 所属目录 | `JobsGenesis/JobsCommand@iOS/其他` |
| 主要用途 | 创建并启动新的 iOS 模拟器 |
| 依赖工具 | `xcrun simctl`、`open`、`osascript`、`fzf`、`brew` |
| 是否可能联网 | 是。首次安装 Homebrew / fzf 或选择升级时会联网 |
| 是否可能修改环境 | 是。首次安装 Homebrew 时可能写入 shell 配置文件 |
| 是否含高风险操作 | 是。强制关闭模拟器必须输入 `YES` |
| 日志位置 | 系统临时目录中的 `【MacOS】📱双击初始化iOS模拟器.<进程编号>.log`，确认后创建；只读入口不写日志 |

## <span id="jobs-toc-heading-4" data-jobs-toc="v2">三、运行方式 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 推荐方式：双击 `【MacOS】📱双击初始化iOS模拟器.command`。
- 终端方式：

  ```shell
  cd '.'
  chmod +x './【MacOS】📱双击初始化iOS模拟器.command'
  './【MacOS】📱双击初始化iOS模拟器.command'
  ```

- 脚本启动后会先打印内置自述，并等待回车确认。确认前不会进入模拟器清理、依赖安装或模拟器创建流程。
- 取消方式：在确认前或交互选择阶段按 `Ctrl+C` 终止。

- 只读体检（不清场或安装依赖）：

  ```shell
  /bin/zsh './【MacOS】📱双击初始化iOS模拟器.command' --check
  ```

## <span id="jobs-toc-heading-5" data-jobs-toc="v2">四、执行流程 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

1、打印脚本内置自述，说明用途、影响范围、日志位置和取消方式。帮助与只读体检先分流，不进入后续清场和安装。

2、交互入口确认后初始化 zsh，兼容路径里的中文、空格和特殊符号，并体检当前 Xcode / simctl 和同一 Xcode 的模拟器界面。

3、检查 `Xcode` / `xcodebuild` / `XCBBuildService` / Booted 模拟器状态。

4、按风险分级处理 `Simulator.app`：

  | 当前状态 | 默认策略 |
  | --- | --- |
  | 检测到 Xcode 构建进程 | 跳过清理，避免中断编译 |
  | 检测到 Booted 模拟器 | 保留现有模拟器 |
  | 无 Booted 设备但 Simulator 仍运行 | 温和退出 `Simulator.app` |
  | 用户输入 `YES` 强制清场 | 执行 `xcrun simctl shutdown all`，退出并必要时 `pkill` |

5、自检 [**Homebrew**](https://brew.sh/)：未安装则安装；已安装时询问是否更新。

6、自检 [**fzf**](https://formulae.brew.sh/formula/fzf)：未安装则安装；已安装时询问是否升级。

7、从完整 `devicetypes` 清单选择 iPhone / iPad 型号，不隐藏传统型号；有确认支持的已装系统的型号优先，其次为兼容信息未知，最后是没有可搭配系统的型号，组内保留原顺序。本机没有任何已装系统可搭配的型号在列表中带“（本机无可搭配系统）”标注，选择前即可识别，标注不会进入设备名。按回车选定当前高亮型号。

8、按选定型号匹配可用 iOS Runtime，排除明确不兼容项并按展示名和标识去重，并先打印“本机已装 N 个 iOS 系统，其中 M 个匹配该型号”；确认支持的系统优先、组内最新优先，按回车选中当前高亮项，系统列表首行可返回型号选择。未被 Xcode 明确列为支持的系统带“（未确认支持）”标注，命名前再次提示风险。有效 Runtime 支持名单优先于通用版本范围；元数据缺失或不完整时，只用有效上下限排除明确越界项，其余保留为未知。交互创建必须使用健康 `fzf`；缺失或损坏时明确停止，不继续编号选择。独立入口保留已有依赖安装 / 升级门禁，复检失败不进入创建；右键入口只提示修复，不自动安装。没有可搭配系统时说明原因并停止，选中「重新选择型号和系统」可回到机型选择，不尝试已知不兼容组合。

9、选好型号和系统后，可直接回车使用提示中的默认名，或输入名称后回车。名称有效即执行 `simctl create`。按 `←` 返回系统选择，按 `Ctrl+C` 或遇到 EOF 取消。

- 默认名为 `型号名@年.月.日 时:分:秒-进程号`，例如 `iPhone 18 Pro@2026.10.21 11:31:49-35685`。设备和系统的兼容性标注只用于选择。创建前刷新 `xcrun simctl list devices --json`，默认名冲突时依次追加 ` (2)`、` (3)`。
- 自定义名称可用中文和空格。重名、仅含空白、包含控制字符或以连字符开头时，提示重新输入，已有设备保持不变。

10、创建成功后执行 `boot`，打开同一 Xcode 的 `Simulator.app` 或 Device Hub，并通过 `bootstatus` 确认启动；启动失败保留新设备与 UDID。由同目录 Flutter 运行脚本调用时，启动成功后回传精确 UDID，运行脚本据此选择新设备。

11、正常创建只选择一轮型号和系统。Xcode 明确返回 `Incompatible device` 时，可选中「重新选择型号和系统」重选。其它错误停止流程，避免重复创建。

## <span id="jobs-toc-heading-6" data-jobs-toc="v2">五、交互规则 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 脚本启动确认：直接回车继续，`Ctrl+C` 取消。
- Homebrew / fzf 已安装时的更新升级：直接回车跳过，输入任意字符后回车执行。
- 强制关闭所有模拟器：必须输入 `YES`，其它输入一律取消强制清场。
- 型号和 Runtime 选择：fzf 用回车确认当前高亮项，Runtime 面板按 `←` 返回型号，Esc / Ctrl+C 取消；返回、取消、空选或依赖失败均不创建或启动模拟器，选择器异常保留失败状态。`--help` / `--check` 不使用选择器，也不安装依赖。
- 命名时直接回车采用默认名，输入自定义名称后回车即可创建，按 `←` 返回系统选择。
- 无匹配系统或组合不兼容时，选中「重新选择型号和系统」可返回型号列表，按 `Esc` 或 `Ctrl+C` 停止。
- 无交互终端：无参数入口停止，`--help` / `--check` 仍可只读运行。

## <span id="jobs-toc-heading-7" data-jobs-toc="v2">六、执行前检查 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 确认本机已安装 [**Xcode**](https://developer.apple.com/xcode)，并安装过至少一个 iOS Simulator Runtime。
- 如果正在编译项目，建议保持默认跳过清理，不要输入 `YES` 强制关闭模拟器。
- 如果当前已有重要调试会话在模拟器里运行，不要输入 `YES`。
- 首次运行如果需要安装 Homebrew / fzf，请确认网络可用。

## <span id="jobs-toc-heading-8" data-jobs-toc="v2">七、流程图 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```mermaid
graph TD
  A([开始]) --> B[打印自述并解析参数]
  B --> U{请求类型}
  U -->|帮助| P
  U -->|只读体检| T[检查工具链和真实清单]
  T --> P
  U -->|交互创建| V{终端确认}
  V -->|取消或无终端| P
  V -->|确认| C[初始化 zsh 并体检 Xcode]
  C --> D{是否有 Xcode 构建或 Booted 模拟器}
  D -->|有| E[默认保留现有状态]
  D -->|无| F{Simulator 是否假后台残留}
  F -->|是| G[温和退出 Simulator.app]
  F -->|否| H[继续]
  E --> I{用户是否输入 YES 强制清场}
  I -->|是| J[关闭所有模拟器并退出残留进程]
  I -->|否| H
  G --> H
  J --> H
  H --> K[自检 Homebrew 和 fzf]
  K --> L[完整机型按已装系统兼容性推荐]
  L --> M[选择匹配的 Runtime]
  M -->|左键返回| L
  M --> Q{输入模拟器名称}
  Q -->|返回系统选择| M
  Q -->|重名或格式错误| Q
  Q -->|取消| P
  Q -->|回车用默认名或提交有效名称| N{创建结果}
  N -->|明确不兼容| W{重新选择型号和系统?}
  W -->|是| L
  W -->|取消| R
  N -->|其它失败| R[显示错误并停止]
  R --> P
  N -->|成功| O[启动模拟器并保留新 UDID]
  O --> P([结束])
```

## <span id="jobs-toc-heading-9" data-jobs-toc="v2">八、常见问题 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 没有看到可选设备：

  确认 `xcrun simctl list devicetypes` 能输出 iPhone 设备类型，并确认 Xcode 命令行工具指向正确。

- 没有看到可选 Runtime：

  打开 Xcode 安装 iOS Simulator Runtime，或在 Xcode 设置里下载对应平台运行时。

- 创建失败并提示组合不支持：

  某些新设备型号不能搭配旧系统版本。选中「重新选择型号和系统」可回到机型列表，取消即停止。

- 新模拟器的名字怎么来的：

  提示中会显示含机型、日期、时间和进程号的默认名，回车即可使用。也可直接输入中文或英文名称。提交时若与已有设备重名，默认名会自动添加序号，自定义名会提示重新输入。

- 日志在哪里看：

  日志为系统临时目录中的 `【MacOS】📱双击初始化iOS模拟器.<进程编号>.log`，确认后创建；创建业务输出同步记录为纯文本。只读入口不留日志，JSON 快照退出时清理。

- 最新系统只显示 Duo：

  完整型号与 Runtime 的支持名单是两回事。所有机型仍可查看，兼容性只影响推荐顺序；选定型号后匹配系统，并打印“本机已装 N 个 iOS 系统，其中 M 个匹配该型号”。本机 88 个机型中 25 个（iPhone 8 / 7 / 6s、iPad Air 2 等）没有可搭配的已装系统，列表中带“（本机无可搭配系统）”标注；例如本机首选 iPhone 18 Pro 自动以 iOS 27.0 排首位，不再搭配仅支持 Duo 的 27.1。只装 Duo 系统时则优先推荐 Duo。可用 `--check` 只读查看当前电脑的推荐组合；未确认支持的组合仍由 Xcode 的 `simctl create` 最终判定。

## <span id="jobs-toc-heading-10" data-jobs-toc="v2">九、风险边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 提交有效名称后创建一个新的模拟器设备，并启动当前 Xcode 的 Simulator / Device Hub。
- 首次缺少 Homebrew / fzf 时，脚本会尝试安装依赖。
- 已安装 Homebrew / fzf 时，脚本不会默认升级；只有输入任意字符后回车才执行升级。
- 强制关闭所有模拟器属于高风险操作，必须输入 `YES` 才会继续。
- 验证仅运行系统 JSON 解析、隔离命令替身及只读 `--check`；没有执行真实 `brew` 安装升级、模拟器清场或创建设备。目标机器的自动化授权和真实创建需要实际运行验收。

2026-12-13 通过双击脚本的语法检查和隔离测试。使用测试设备清单及模拟的创建调用，核对默认命名、自定义名称、冲突及格式错误重试、EOF 取消。未操作实际模拟器。

2026-10-21 验证：独立脚本与右键脚本各通过同一套 57 项 / 429 断言隔离回归，核心标记块逐字节一致；包含完整脚本特殊路径运行、fzf 一路回车采用兼容组合、Duo 单 Runtime 默认推荐、兼容元数据与版本边界、机型“（本机无可搭配系统）”标注、系统“（未确认支持）”标注与确认前风险提示、无匹配系统时精确 `r` 重选，以及 `catalog-summary` 数量汇总验证。两侧真实只读体检均列出 88 种 iPhone / iPad（其中 63 个已有可搭配系统，25 个本机无可搭配系统）、iOS 27.0 支持 62 个机型与 27.1 支持 1 个机型，推荐组合均为 iPhone 18 Pro / iOS 27.0；用户日志中的 18 Pro / 27.1 不兼容组合已在系统选择阶段排除。未重新部署右键 App，也未创建真实模拟器。

[**Homebrew**](https://brew.sh/) 安装路径由用户选择：已有可运行安装时复用；确实需要安装时先强提示，只有精确输入大写 `YES` 才选择系统标准目录，其它输入或直接回车选择当前用户的 `.local/homebrew`。`YES` 只表示选择路径，权限与密码由官方安装器实际处理；有管理员权限也可以选用户目录。选定路径失败立即停止，不自动切换；`Ctrl+C` / 输入结束取消整个任务。

**终端配色保护：** 独立运行时，在支持完整保存与恢复配色的交互终端中临时使用黑底白字及统一强调色；正常结束、失败或可捕获中断后恢复进入前的配色，不修改终端全局偏好或 Shell 启动配置。不支持完整保护、无交互终端、`NO_COLOR`、既有纯文本模式和 Sourcetree 场景不切换配色，并沿用纯文本输出约定。强制终止（如 `kill -9`）无法由脚本自身保证恢复，请使用运行时显示的独立恢复入口。

Homebrew 下载按当前公网出口选源。仅中国大陆出口优先测试清华和中科大镜像。境外和地区未知时只测官方线路，低速或失败重试也不访问大陆镜像。跳过更新且无需下载时不探测。保留用户显式源，不改全局配置。 交互终端的退出码零绿、非零红，日志为纯文本。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>

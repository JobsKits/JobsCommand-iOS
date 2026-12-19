# `【MacOS】📦双击自动生成ipa文件.command`

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [一、脚本用途](#jobs-toc-heading-2)
  - [1.1、适用场景](#jobs-toc-heading-3)
  - [1.2、不适用场景](#jobs-toc-heading-4)
- [二、运行方式](#jobs-toc-heading-5)
  - [2.1、命令参数](#jobs-toc-heading-6)
- [三、实际执行流程](#jobs-toc-heading-7)
- [四、🆚 fastlane](#jobs-toc-heading-8)
  - [4.1、怎么选](#jobs-toc-heading-9)
  - [4.2、当前结论](#jobs-toc-heading-10)
- [五、已知风险与限制](#jobs-toc-heading-11)
- [六、日志与排查](#jobs-toc-heading-12)
  - [6.1、常见问题](#jobs-toc-heading-13)
    - [6.1.1、生成了 IPA，但装不上](#jobs-toc-heading-14)
    - [6.1.2、选错了工程或 Scheme](#jobs-toc-heading-15)
    - [6.1.3、找不到 .app](#jobs-toc-heading-16)
- [七、流程图](#jobs-toc-heading-17)
- [八、验证状态](#jobs-toc-heading-18)

</details>
<!-- jobs-toc:end -->

---

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 <font id=前言>前言</font></span><!-- jobs-toc:heading-end -->

- 本文档对应脚本：`./【MacOS】📦双击自动生成ipa文件.command`。
- 脚本当前定位是：从 [**Xcode**](https://developer.apple.com/xcode) 已经生成的真机 `.app` 中选择目标，并封装为 `Payload/*.ipa`。
- **能力边界**：脚本当前不会从源码执行编译、`archive`、`-exportArchive`、分发签名、证书同步或上传；它不是完整的 iOS 发布流水线。
- 脚本使用 macOS 原生 `zsh` 和系统命令完成本地封装，不依赖 [**Ruby**](https://www.ruby-lang.org)；如需可复现构建、签名、TestFlight、App Store 或 CI，应优先采用 [**fastlane**](https://fastlane.tools)。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、脚本用途 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

| 项目 | 当前行为 |
| --- | --- |
| 工程识别 | 递归查找 `.xcworkspace` / `.xcodeproj`，优先列出 Workspace |
| Scheme 选择 | 读取 `xcodebuild -list`，优先展示名称为 `B` 或以 `B_` 开头的 Scheme |
| `.app` 定位 | 先读取 Build Settings，再从 `DerivedData` 回退查找 |
| IPA 生成 | 把已有 `.app` 复制到临时 `Payload`，再用 `zip` 生成 `.ipa` |
| 默认配置 | `Release` |
| 默认输出 | 桌面 |
| 联网 | IPA 封装流程不需要联网 |
| 第三方依赖 | 交互选择需要 [**fzf**](https://formulae.brew.sh/formula/fzf)；缺失或损坏时停止并提示安装 |
| 当前不负责 | 编译、测试、Archive、Export、签名管理、版本号、TestFlight、App Store |

### <span id="jobs-toc-heading-3" data-jobs-toc="v2">1.1、适用场景 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 已经通过 Xcode 或其它流程生成了正确签名的真机 `.app`，只想快速封装成 `.ipa`。
- 个人本机临时测试，接受使用本机现有 `DerivedData`。
- 希望保留“双击运行、可视化选择、完成后在 Finder 定位产物”的轻量交互。

### <span id="jobs-toc-heading-4" data-jobs-toc="v2">1.2、不适用场景 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 需要保证“每次都从当前源码重新构建”的正式包。
- 需要 `Development`、`Ad Hoc`、`Enterprise`、`App Store Connect` 等规范导出。
- 需要自动管理证书、描述文件、Bundle ID、Entitlements 或多 Target 签名。
- 需要上传 TestFlight / App Store、提交审核、管理商店元数据或接入 CI。

## <span id="jobs-toc-heading-5" data-jobs-toc="v2">二、运行方式 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

运行前确认：

- 已安装 Xcode，并且 `xcodebuild` 可用。
- 目标 Scheme 已经生成真机 `.app`，对应目录通常带有 `iphoneos`。
- 多工程环境优先显式传入 `--project` 和 `--scheme`，避免回退逻辑选择错误目标。
- 交互面板使用方向键或输入搜索，`Enter` 确认，`Esc` / `Ctrl+C` 取消。Scheme 面板按 `←` 返回工程选择，重新进入时定位上次工程；顶部和底部均显示按键提示。`--project` 已预选工程时，Scheme 为首层，不显示不存在的上层入口。
- 需要交互选择时先检查 fzf 路径、版本和提示能力；缺失时可运行 `brew install fzf`，脚本不会自动安装或采用列表第一项。两个目标都通过参数明确指定时无需选择器。
- 如果输出目录已有同名 `.ipa`，先移走旧文件，避免 `zip` 更新旧压缩包时保留已经删除的历史条目。

推荐双击 `./【MacOS】📦双击自动生成ipa文件.command` 运行。终端方式如下：

```shell
chmod +x './【MacOS】📦双击自动生成ipa文件.command'
./【MacOS】📦双击自动生成ipa文件.command
```

脚本会先打印内置自述并等待回车确认；运行时不会读取或显示本 README。

### <span id="jobs-toc-heading-6" data-jobs-toc="v2">2.1、命令参数 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```shell
./【MacOS】📦双击自动生成ipa文件.command \
  --project '/path/to/App.xcworkspace' \
  --scheme 'App' \
  --config 'Release' \
  --out "${HOME}/Desktop" \
  --confirm
```

| 参数 | 作用 | 备注 |
| --- | --- | --- |
| `--project` | 指定 `.xcworkspace` 或 `.xcodeproj` | 建议多工程环境显式传入 |
| `--scheme` | 指定 Scheme | 未传入时自动读取并选择 |
| `--config` | 指定 Configuration | 默认 `Release`；当前只影响 `.app` 路径解析 |
| `--out` | 指定 IPA 输出目录 | 默认桌面 |
| `--confirm` | 封装前再次确认工程、Scheme、配置和输出目录 | `←` 返回最近一次交互选择，两个目标均由参数指定时仅确认或取消 |
| `--target` | 当前仅解析和记录 | **尚未参与选择或打包，不应依赖** |

## <span id="jobs-toc-heading-7" data-jobs-toc="v2">三、实际执行流程 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

1、打印脚本内置自述，等待回车确认。

2、解析命令参数并初始化日志。

3、以脚本所在 Git 仓库为默认扫描根目录。

4、查找并选择 `.xcworkspace` 或 `.xcodeproj`。

5、通过 `xcodebuild -list` 读取并选择 Scheme；按 `←` 返回工程重新选择，取消则结束且不封装 IPA。

6、通过 `xcodebuild -showBuildSettings` 解析 `CODESIGNING_FOLDER_PATH`，或者组合 `TARGET_BUILD_DIR` 与 `WRAPPER_NAME`。

7、如果 Build Settings 没有定位到可用 `.app`，从 `DerivedData` 中回退选择最近修改的 `iphoneos/*.app`。

8、创建输出目录，将 `.app` 复制到临时 `Payload` 目录，压缩生成 `.ipa`。

9、在 Finder 中定位生成结果。

> 注意：第 6 步只是读取构建设置，不会触发 Build；第 7 步可能命中旧产物。文件扩展名是 `.ipa`，不等于它已经符合目标分发方式的签名和导出要求。

## <span id="jobs-toc-heading-8" data-jobs-toc="v2">四、🆚 fastlane <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

[**fastlane**](https://fastlane.tools) 是移动端构建与发布自动化工具集。它不替代 Xcode 编译器，而是通过 `Fastfile` 中的 Lane 编排 `xcodebuild`、测试、签名、版本号、截图、TestFlight、App Store 和通知等动作。

对比基线：

- README 核对日期：`2026-07-24`。
- 本机核对版本：`fastlane 2.237.0`。
- 官方能力参考：[build_app](https://docs.fastlane.tools/actions/build_app/)、[match](https://docs.fastlane.tools/actions/match/)、[TestFlight](https://docs.fastlane.tools/actions/testflight/)、[deliver](https://docs.fastlane.tools/actions/deliver/)。

| 能力 | 当前 `.command` 脚本 | fastlane |
| --- | --- | --- |
| 双击交互 | 原生支持 | 默认命令行；可再包一层 `.command` |
| 从源码重新构建 | **不支持** | `build_app` / `gym` 支持 |
| Archive 与 Export | **不支持** | 支持标准 `archive`、导出和 IPA 生成 |
| 已有 `.app` 快速压成 IPA | 支持，流程轻量 | 可以实现，但仅做这一步偏重 |
| 分发签名 | 不处理、不重签 | 可配置自动签名或导出选项 |
| 证书与描述文件 | 不管理 | 可通过 `match` 统一管理 |
| 多 Scheme / 多环境 | 交互选择；配置较弱 | Lane、参数、环境变量均可编排 |
| 单元测试 / UI 测试 | 不支持 | 可通过 `run_tests` / `scan` 编排 |
| 版本号 / Build 号 | 不支持 | 支持自动读取和递增 |
| TestFlight | 不支持 | `upload_to_testflight` / `pilot` 支持 |
| App Store | 不支持 | `upload_to_app_store` / `deliver` 支持 |
| 商店截图与元数据 | 不支持 | 支持截图、元数据与提审流程 |
| CI / 团队复现 | 弱，依赖本机 `DerivedData` | 强，可接入主流 CI |
| 依赖成本 | 低，主要依赖 macOS / Xcode | 较高，建议用 Bundler 和 `Gemfile` 锁定版本 |
| 维护成本 | 功能越多，Shell 自维护成本越高 | 初始配置较多，后续发布流程更标准 |

### <span id="jobs-toc-heading-9" data-jobs-toc="v2">4.1、怎么选 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- **只想把已经构建并签名的 `.app` 临时封装成 IPA**：保留当前脚本更直接。
- **想要真正的“一键从源码生成可分发 IPA”**：使用 fastlane `build_app`，或者补齐原生 `xcodebuild archive` + `-exportArchive`。
- **要发 TestFlight / App Store、多人协作或接入 CI**：优先 fastlane。
- **兼顾 Jobs 双击体验与发布能力**：推荐保留 `.command` 作为交互入口，由它调用 `bundle exec fastlane ios <lane>`；核心构建、签名和上传逻辑放进 `Fastfile`。

### <span id="jobs-toc-heading-10" data-jobs-toc="v2">4.2、当前结论 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

当前脚本是“已有 `.app` 的轻量 IPA 封装器”，fastlane 是“可扩展的构建与发布流水线”。两者不是同一级别的完整替代关系：

- 本地临时封装：当前脚本更轻。
- 正式构建与发布：fastlane 明显更完整、更可复现。

## <span id="jobs-toc-heading-11" data-jobs-toc="v2">五、已知风险与限制 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- **不是干净构建**：脚本不会执行 `clean`、`build` 或 `archive`，可能封装旧 `.app`。
- **不是规范导出**：脚本没有 `ExportOptions.plist`，也不执行 `xcodebuild -exportArchive`。
- **不验证签名**：封装前没有执行 `codesign --verify`，无法保证 IPA 可安装或可上传。
- **回退目标存在歧义**：如果找不到同名 `.app`，会选择 `DerivedData` 中最近修改的任意 `iphoneos/*.app`。
- **fzf 发现范围**：脚本在收窄业务 `PATH` 前保存当前环境中的 fzf 绝对路径，菜单沿用该路径；启动环境仍须能发现已安装的选择器。缺失时停止，不退化为首项。
- **同名 IPA 可能被增量更新**：`zip` 没有先删除旧 IPA，旧压缩包中的历史文件可能残留。
- **`--target` 尚未生效**：当前只记录参数，没有参与 Target 或 Scheme 选择。

## <span id="jobs-toc-heading-12" data-jobs-toc="v2">六、日志与排查 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 日志文件：系统 `/tmp` 目录中的 `【MacOS】📦双击自动生成ipa文件.command.log`。
- 失败时脚本会尝试自动打开日志。
- 优先检查以下字段：`XCODEBUILD_LIST_EXIT`、`XCODEBUILD_SHOWBUILDSETTINGS_EXIT`、`DERIVED_MATCH_COUNT`、`app_path`、`ipa`。

### <span id="jobs-toc-heading-13" data-jobs-toc="v2">6.1、常见问题 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

#### <span id="jobs-toc-heading-14" data-jobs-toc="v2">6.1.1、生成了 IPA，但装不上 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

`.ipa` 只是封装格式。先确认内部 `.app` 面向真机、签名有效、描述文件包含目标设备，并且导出方式符合用途。正式分发建议改用 Xcode Archive / Export 或 fastlane `build_app`。

#### <span id="jobs-toc-heading-15" data-jobs-toc="v2">6.1.2、选错了工程或 Scheme <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

交互选择 Scheme 时可按 `←` 返回工程重新选择；也可显式传入：

```shell
./【MacOS】📦双击自动生成ipa文件.command \
  --project '/path/to/App.xcworkspace' \
  --scheme 'App'
```

#### <span id="jobs-toc-heading-16" data-jobs-toc="v2">6.1.3、找不到 `.app` <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

先在 Xcode 中为真机完成一次构建，再检查目标 Configuration 和 Scheme；或者改用 fastlane 直接从源码构建。

## <span id="jobs-toc-heading-17" data-jobs-toc="v2">七、流程图 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```mermaid
flowchart TD
    A([开始]) --> B[打印内置自述并等待回车]
    B --> C[解析参数并初始化日志]
    C --> D[选择 Workspace 或 Project]
    D --> E[读取并选择 Scheme]
    E -->|左方向键| D
    D -->|取消| L
    E -->|取消| L
    E --> F[读取 Build Settings 定位 app]
    F --> G{目标 app 是否存在}
    G -->|否| H[从 DerivedData 回退匹配]
    G -->|是| I[复制到临时 Payload]
    H --> I
    I --> J[zip 生成 IPA]
    J --> K[Finder 定位产物并输出日志]
    K --> L([结束])
```

## <span id="jobs-toc-heading-18" data-jobs-toc="v2">八、验证状态 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- `zsh -n ./【MacOS】📦双击自动生成ipa文件.command`：已通过。
- 工程 / Scheme 往返、预选参数跳层、取消、缺失选择器与异常退出传播使用隔离夹具验证；真实 fzf 已验证无匹配查询时的左键返回，无实际 `xcodebuild` 或 IPA 封装。
- 已核对本机 `fastlane 2.237.0` 与官方文档。
- 未实际执行 IPA 打包、签名、安装、TestFlight 或 App Store 上传。

[**Homebrew**](https://brew.sh/) 安装路径由用户选择：已有可运行安装时复用；确实需要安装时先强提示，只有精确输入大写 `YES` 才选择系统标准目录，其它输入或直接回车选择当前用户的 `.local/homebrew`。`YES` 只表示选择路径，权限与密码由官方安装器实际处理；有管理员权限也可以选用户目录。选定路径失败立即停止，不自动切换；`Ctrl+C` / 输入结束取消整个任务。

**终端配色保护：** 独立运行时，在支持完整保存与恢复配色的交互终端中临时使用黑底白字及统一强调色；正常结束、失败或可捕获中断后恢复进入前的配色，不修改终端全局偏好或 Shell 启动配置。不支持完整保护、无交互终端、`NO_COLOR`、既有纯文本模式和 Sourcetree 场景不切换配色，并沿用纯文本输出约定。强制终止（如 `kill -9`）无法由脚本自身保证恢复，请使用运行时显示的独立恢复入口。

Homebrew 下载按当前公网出口选源。仅中国大陆出口优先测试清华和中科大镜像。境外和地区未知时只测官方线路，低速或失败重试也不访问大陆镜像。跳过更新且无需下载时不探测。保留用户显式源，不改全局配置。 交互终端的退出码零绿、非零红，日志为纯文本。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>

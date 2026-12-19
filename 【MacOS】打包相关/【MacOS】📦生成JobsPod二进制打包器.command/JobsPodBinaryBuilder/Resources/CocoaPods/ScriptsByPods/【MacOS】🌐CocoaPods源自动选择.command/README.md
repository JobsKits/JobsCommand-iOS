# `CocoaPods 公共源自动选择`

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [一、选择规则](#jobs-toc-heading-2)
- [二、运行与日志](#jobs-toc-heading-3)

</details>
<!-- jobs-toc:end -->

---

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 <font id=前言>前言</font></span><!-- jobs-toc:heading-end -->

本包随 Jobs Pod 二进制打包器复制到临时宿主与消费 Demo，由生成的 `Podfile` 在[网络适配](<../【MacOS】🌐CocoaPods网络适配.command/README.md>)之后同步加载。[**CocoaPods**](https://cocoapods.org/) 会按本次网络测试结果选择官方 CDN 或 [**GitHub Specs**](https://github.com/CocoaPods/Specs)，后续源码下载继续使用同一本次进程环境。

自动选源时，大陆出口优先使用本机已登记且样本匹配的[清华 Specs 镜像](https://mirrors.tuna.tsinghua.edu.cn/help/CocoaPods/)和可用 CDN。境外和地区未知时，只比较官方 CDN 与 GitHub。即使官方超时或不可用，也不会自动探测本机已登记的大陆镜像。指定 `cdn` 或 `git` 时保持指定源。地区探测最多 3 秒，仅从 Cloudflare trace 读取地区码。清华镜像仅在已缓存指定版本的有效 podspec 且远端 HEAD 可用时参与，GitHub HEAD 同时可核验却不一致时跳过镜像。不会主动添加镜像仓库。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、选择规则 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

| 场景 | 结果 |
| --- | --- |
| 真实 `pod install` / `pod update` | 测试两源中同一个 podspec；Git 源额外验证仓库协议；按有效响应和耗时选择 |
| 查询命令 | 不联网，根据现有锁及可读 Git 缓存回退，否则使用官方 CDN |
| 两源不可用或模块异常 | 明确告警并回用可用缓存源或 CDN 默认值，不删除锁或 Pods、不升级依赖 |

样本依次取显式 `JOBS_SPECS_SAMPLE_PATH`、公共源锁定的 Pod 和版本、官方分片索引或其镜像发现的稳定 AFNetworking 版本。两源均核对指定 podspec 的 JSON 名称和版本。索引未给出可用版本时记录本轮未验证 podspec，并沿用回退策略。

选择只映射已核验的公共源，不替换私有源、依赖版本或校验值。锁来源适配仅作用于本次 CocoaPods 锁对象，正常安装成功后再由 CocoaPods 写锁文件，严格部署比较保持原样。打包器的 `--no-repo-update` 继续保留，不因探测额外执行仓库更新。

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、运行与日志 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

生成工程正常执行 `pod install` 无需另设命令；独立诊断从本目录运行：

```zsh
/bin/zsh './【MacOS】🌐CocoaPods源自动选择.command'
```

| 环境变量 | 默认值 | 含义 |
| --- | --- | --- |
| `JOBS_SPECS_SOURCE` | `auto` | `auto` / `cdn` / `git` |
| `JOBS_SPECS_PROBE_TIMEOUT` | `8` | 单源探测秒数，`1..30` |
| `JOBS_SPECS_CONNECT_TIMEOUT` | `2` | 连接秒数，不能大于单源预算 |

每个生成工程独立写系统临时目录中的 `jobs-cocoapods-source-<工程路径摘要>.log`；诊断不运行安装。迁移工程需同时保留生成的 `Podfile` 和两个 `ScriptsByPods` 包；选源成功不表示源码下载或工程集成已成功。

**终端配色保护：** 独立运行时，在支持完整保存与恢复配色的交互终端中临时使用黑底白字及统一强调色；正常结束、失败或可捕获中断后恢复进入前的配色，不修改终端全局偏好或 Shell 启动配置。不支持完整保护、无交互终端、`NO_COLOR`、既有纯文本模式和 Sourcetree 场景不切换配色，并沿用纯文本输出约定。强制终止（如 `kill -9`）无法由脚本自身保证恢复，请使用运行时显示的独立恢复入口。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>

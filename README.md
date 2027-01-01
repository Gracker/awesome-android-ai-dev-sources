# Awesome Android AI Dev Sources

![GitHub stars](https://img.shields.io/github/stars/Gracker/awesome-android-ai-dev-sources?style=social) ![GitHub last commit](https://img.shields.io/github/last-commit/Gracker/awesome-android-ai-dev-sources) ![Sources](https://img.shields.io/badge/信息源-254-blue)

> 面向开发者的 Android、AI 与工程效率信息源目录，收录技术博客、官方文档、开源项目和订阅源。

## 👤 关于作者

| | |
|-|-|
| **博客** | [androidperformance.com](https://www.androidperformance.com/) — Android 性能优化技术博客，专注启动、内存、功耗、滑动 |
| **Android 技术内幕** | [wiki.androidperformance.com](https://wiki.androidperformance.com/) — 从 App、Framework 到 Native 和内核的 Android 系统知识库 |
| **知乎** | [@Gracker](https://www.zhihu.com/people/gracker) |
| **即刻** | [@Gracker](https://okjk.co/pJbjFa) |
| **公众号** | AndroidPerformance |
| **掘金** | [@Gracker](https://juejin.cn/user/1816846860560749) |
| **微信** | 553000664（星球/群相关） |

**快速导航**
[🤖 Android 官方资源](#androidofficial) · [📱 Android 技术博客](#androidblog) · [🌐 Android 社区](#androidcommunity) · [🧠 AI & LLM](#ai) · [💻 优质技术博客](#generaltech) · [🛠 开发工具](#tools)

---

## 🔥 最近收录
> 按收录日期排列 · 目录更新于 2027-01-01

| 信息源 | 领域 | 描述 |
|--------|------|------|
| **Appcanto** [🌐](https://appcanto.com/en) [🐙](https://github.com/Younkyum/appcanto-mcp) | 🛠 开发工具 | 面向 Android 与 iOS 独立开发者的应用营收、结算日历、ASO 排名与只读远程 MCP（https://api.appcanto.com/mcp）平台。统一接入 Google Play Console、App Store Connect、AdMob、AdSense 与 GA4，提供 21 个 MCP 工具（12 个只读分析 + 9 个管理）供 Claude Code 和 Cursor 通过 Personal Bearer token（act_...）查询数据，无需在本地保存商店后台密钥；提供免费版（$0）及 Pro/Max 付费方案与免登录网页手续费/结算计算器。 |
| **Lynx 的技术博客 · 深度研究** [🌐](https://blog.lynxflow.co/categories/deep-research/) | 🧠 AI & LLM | 中文技术专栏，记录 LoRA 微调、模型生成结构化 JSON 的评测和编程助手自动操作浏览器的实验。 |
| **Alook** [🐙](https://github.com/alookai/alook) [🌐](https://alook.ai/) [📡](https://github.com/alookai/alook/releases.atom) | 🧠 AI & LLM | 将本机运行的 Claude Code、Codex 等编程助手接入团队共享频道。源码包含消息路由和不同命令行工具的适配实现。 |
| **DroidXRay** [🐙](https://github.com/XueHua-s/DroidXRay) [🌐](https://droidxray.pages.dev/zh/) [📡](https://github.com/XueHua-s/DroidXRay/releases.atom) | 🛠 开发工具 | Android 应用进程内调试工具，在调试包中通过浏览器或 MCP 查看 OkHttp 请求、模拟响应、查询 SQLite 数据和检查 Compose 语义树。 |
| **pi-n** [🐙](https://github.com/zhexusun10/pi-n) [📡](https://github.com/zhexusun10/pi-n/releases.atom) | 🧠 AI & LLM | 基于 Pi 的本地编程工作台。源码和测试展示如何精简系统提示词、按任务依赖传递工作区变更，并在审查后局部返工。 |
| **AI Pricing MCP & Error Reference** [🐙](https://github.com/suzhe-ai/ai-pricing-mcp) [📡](https://github.com/suzhe-ai/ai-pricing-mcp/releases.atom) | 🧠 AI & LLM | 第三方 MCP 示例，展示模型 API 费用估算、提示缓存成本计算和错误信息分类。部分费率写在代码中，分类可能误判，结果含商业推广链接。 |
| **X 破茧 · 软件开发** [🌐](https://articles.xdecocoon.com/industries/软件开发/) [🐙](https://github.com/AprogrammingEnthusiast/xdecocoon) | 💻 优质技术博客 | 按收藏量整理 X 上的软件工程长文，涵盖代码审查和 Agent 评测。提供中英文 AI 辅助摘要、作者、日期及原文链接。 |
| **The Late Edition** [🌐](https://lidnight.app/en/intel/coding/) [🐙](https://github.com/whereisdw/claude-code-breaking-changes) [📡](https://lidnight.app/intel/feed-en.xml) | 🧠 AI & LLM | 追踪 Claude Code、Codex、Gemini CLI 等工具的版本变化，链接上游发布说明。提供 Claude Code 变更数据和全站英文 Atom。 |
| **LogBrew** [🐙](https://github.com/LogBrewCo/sdk/tree/main/kotlin/logbrew-kotlin) [🌐](https://docs.logbrew.co/guides/android) | 🛠 开发工具 | 应用监控、错误追踪、日志与分布式链路追踪平台。提供 MIT 开源 Kotlin/Android SDK 与崩溃/ANR 上报指南，React Native 支持 Android 原生崩溃捕获，并通过托管 MCP 服务器 https://logbrew.co/mcp 让 AI 编程助手排查生产问题。免费额度每月含 10 万条错误和 50 GB 日志，无需绑卡。 |
| **x-crawl** [🐙](https://github.com/coder-hxl/x-crawl) [🌐](https://coder-hxl.github.io/x-crawl/) | 🛠 开发工具 | Node.js 网页数据处理库，项目文档展示如何结合 Ollama 或 OpenAI，从网页内容提取所需字段。 |

<a id="androidofficial"></a>
## 🤖 Android 官方资源
*Android 及相关平台的官方文档、源码、示例和技术频道* · 23 个源

| 信息源 | 描述 |
|--------|------|
| **Android Skills** [🌐](https://developer.android.com/tools/agents/android-skills) [🐙](https://github.com/android/skills) | Android 官方的编码助手技能目录，按开发任务提供指引，可查阅技能源码及使用方式。 |
| **ML Kit GenAI APIs** [🌐](https://developers.google.com/ml-kit/genai/) [🐙](https://github.com/googlesamples/mlkit) | Android 设备端生成式 AI 接口文档，包含支持设备、模型可用性及摘要、改写、图像描述等示例。 |
| **Google AI Edge Gallery** [🐙](https://github.com/google-ai-edge/gallery) | 可在手机上运行模型的开源示例应用，展示设备端聊天、多模态任务和模型管理。 |
| **Android Performance Analyzer** [🌐](https://developer.android.com/android-performance-analyzer) | Android 系统性能剖析工具，文档提供采集、查看 CPU 与 GPU 活动以及分析系统 trace 的入口。 |
| **Android Performance Samples** [🐙](https://github.com/android/performance-samples) | Google 的 Android 性能示例，包含 Macrobenchmark、Baseline Profiles 和可运行的测试项目。 |
| **Android Developers Blog** [🌐](https://developer.android.com/blog) [𝕏](https://x.com/AndroidDev) [▶️](https://www.youtube.com/@AndroidDevelopers) [🐙](https://github.com/android) [📡](https://developer.android.com/static/blog/atom.xml) | Android 官方技术博客，发布平台更新、最佳实践和新功能 |
| **Android Developers Backstage** [🌐](https://androidbackstage.blogspot.com/) [▶️](https://www.youtube.com/@AndroidDevelopers) [🎙️](https://feeds.feedburner.com/AndroidDevelopersBackstage) | Google 工程师主持的 Android 开发播客，深入探讨技术话题 |
| **Perfetto** [🌐](https://perfetto.dev/) [🐙](https://github.com/google/perfetto) | Android/Linux 系统级 trace 工具，替代 Systrace 的下一代方案 |
| **Android Studio** [🌐](https://developer.android.com/studio) [▶️](https://www.youtube.com/@AndroidDevelopers) | 官方 IDE，集成 Profiler、Layout Inspector、App Inspection 等工具 |
| **Android Platform Tools** [🌐](https://developer.android.com/tools/releases/platform-tools) | Google 发布的 Android SDK Platform-Tools 下载入口和版本记录，包含 adb、fastboot 等命令行工具。 |
| **AndroidX** [🌐](https://developer.android.com/jetpack/androidx/versions) [🐙](https://github.com/androidx/androidx) | 按 Jetpack 库查看稳定版、预览版和发布说明，源码可在 AndroidX 仓库查阅。 |
| **Jetpack Compose** [🌐](https://developer.android.com/compose) [🐙](https://github.com/androidx/androidx) | Android 声明式 UI 框架，简化 UI 开发流程 |
| **Android Open Source Project** [🌐](https://source.android.com/) [🔗](https://android.googlesource.com/) | AOSP 官方文档与 Git 仓库索引，可对照平台架构说明和对应版本的源码。 |
| **Kotlin for Android** [🌐](https://developer.android.com/kotlin) | Android 首选语言，官方文档和最佳实践指南 |
| **Google for Developers** [▶️](https://www.youtube.com/@GoogleDevelopers) | Google 开发者官方 YouTube 频道，涵盖 Android、Web、Cloud |
| **Android GPU Inspector (AGI)** [🌐](https://developer.android.com/agi) [🐙](https://github.com/google/agi) | Android GPU 帧分析工具，支持检查渲染调用和着色器；系统级性能剖析可查阅 Android Performance Analyzer。 |
| **Android Vitals** [🌐](https://developer.android.com/google/play/vitals) | Google Play Console 中的应用性能仪表盘，监控崩溃、ANR、启动时间 |
| **谷歌开发者 (公众号)** 💬 谷歌开发者 | Google 官方中文开发者公众号，Android/GCP/ML 技术资讯 |
| **Android Developers (YouTube)** [▶️](https://www.youtube.com/@AndroidDevelopers) | Google Android 官方 YouTube 频道视频更新 |
| **Android Developers (Medium)** [🌐](https://medium.com/androiddevelopers) [📡](https://medium.com/feed/androiddevelopers) | Google Android 团队 Medium 博客 |
| **Kotlin Blog (JetBrains)** [🌐](https://blog.jetbrains.com/kotlin/) [📡](https://blog.jetbrains.com/kotlin/feed/) | JetBrains 官方 Kotlin 博客，语言特性、多平台、Compose |
| **Flutter Blog** [🌐](https://blog.flutter.dev/) [📡](https://medium.com/feed/flutter) | Google Flutter 官方博客，跨平台 UI 框架 |
| **Android (Google Blog)** [🌐](https://blog.google/products-and-platforms/platforms/android/) [📡](https://blog.google/products-and-platforms/platforms/android/rss/) | Google 官方 Android 产品动态博客 |

<a id="androidblog"></a>
## 📱 Android 技术博客
*独立博客、掘金、知乎、公众号* · 65 个源

| 信息源 | 描述 |
|--------|------|
| **Android 技术内幕** [🌐](https://wiki.androidperformance.com/) [🐙](https://github.com/Gracker/android-internals-wiki) | 按 App、Framework、Native 和内核分层组织的 Android 系统知识库，提供源码对照、性能分析案例和网页版目录。 |
| **工匠若水（yanbober）** [🐙](https://github.com/yanbober) | 作者的 Android 示例和原生工具项目，包括文章配套代码、Native 崩溃捕获和 Gradle 插件。 |
| **The Cheese Factory** [🌐](https://inthecheesefactory.com/blog/en) [📡](https://inthecheesefactory.com/blog/en/rss.xml) | 英文 Android 教程存档，涵盖旧版平台的文件共享、相机和运行时权限，适合维护老项目时查阅。 |
| **Drakeet** [🐙](https://github.com/drakeet) | Android 开发者的 GitHub 主页，可查阅 RecyclerView 多类型适配库 MultiType 和移动应用源码。 |
| **子勰的博客** [🌐](https://blog.bihe0832.com/) [📡](https://blog.bihe0832.com/atom.xml) | 中文终端开发与工具笔记，包含 Android 开发组件、调试工具和项目经验。 |
| **开源实验室（张涛）** [🌐](https://kymjs.com/) [📡](https://kymjs.com/feed.xml) | 张涛的个人技术博客，保留 Android 开源项目实践，也记录跨平台应用和 AI 编程实验。 |
| **Joe Birch** [🌐](https://joebirch.co/) [📡](https://joebirch.co/feed/) [𝕏](https://x.com/hitherejoe) | Android GDE、Buffer Android 工程师；joebirch.co 持续产出 Practical Kotlin Multiplatform 系列（含 Ktor networking 等），Android Weekly #735 收录，RSS 可用。英文 Android/KMP 实战向稳定博客。 |
| **Android小码哥** 💬 Android小码哥 | 原创 Android 技术公众号，产出《深度剖析：为什么Android选择了Binder》《Android启动全景图》等高质量 Android 底层/性能分析系列文章 |
| **常利兵的技术分享** [🌐](https://make.dxmwl.com) | Android 开发者独立博客，公众号 Android小码哥 背后的作者，专注 Android Framework、内核及性能优化等硬核底层内容 |
| **马哥的Android技术分享** 💬 马哥的Android技术分享 | Android Framework 实战技术分享，专注 adb sync、编译优化、系统级开发技巧 |
| **Gityuan** [🌐](https://gityuan.com/) [📡](https://gityuan.com/feed.xml) | Android Framework 内核分析，源码级深度解读，质量极高 |
| **Styling Android** [🌐](https://blog.stylingandroid.com/) | 专注于 Android UI 开发，现已全面转向 Compose 系列，持续更新 |
| **Chris Banes** [🌐](https://banes.dev/) [🐙](https://github.com/chrisbanes) | Android 社区知名开发者，现 Google/Flutter 团队，历史文章价值极高 |
| **Romain Guy** [🌐](https://romainguy.dev/) [📝](https://medium.com/@romainguy) | 前 Android 团队核心成员，图形渲染专家，偶尔更新但篇篇精华 |
| **Chet Haase** [📝](https://medium.com/@chethaase) | Developing for Android 系列，Android 团队老将，深入浅出 |
| **Jake Wharton** [🌐](https://jakewharton.com/blog/) [🐙](https://github.com/JakeWharton) | Android 开发传奇人物，虽转做其他语言但博客仍是经典参考 |
| **Karumi Blog** [🌐](https://karumi.com/blog/) | 西班牙 Android 咨询公司技术博客，注重架构和测试 |
| **Antonio Leiva** [🌐](https://antonioleiva.com/) [📡](https://antonioleiva.com/rss.xml) | Antonio Leiva 的技术博客，包含 Kotlin、Android 教程以及较新的 AI 编程实践。 |
| **胡凯 · Android 官方培训课程中文版** [🐙](https://github.com/kesenhoo/android-training-course-in-chinese) | 胡凯发起的 Android Training 中文协作翻译，可查阅早期 Android 官方培训课程。 |
| **AndroidPerformance** [🌐](https://www.androidperformance.com/) [📡](https://www.androidperformance.com/atom.xml) | Android 性能优化技术博客，专注启动速度、内存、功耗、滑动流畅度，Systrace/Perfetto 系列深度教程 |
| **郭霖** [🌐](https://blog.csdn.net/guolin_blog) 💬 郭霖 | CSDN 知名博主，公众号「郭霖」，持续活跃，覆盖 Android 广泛话题 |
| **鸿洋** [🌐](https://blog.csdn.net/lmj623565791) 💬 鸿洋 | CSDN 顶级博主，自定义 View 系列经典，仍活跃 |
| **老罗的 Android 源码分析** [🌐](https://blog.csdn.net/luoshengyang) | Android 源码分析经典系列，深入 Framework 层面 |
| **Innost** [🌐](https://blog.csdn.net/innost) | 《深入理解 Android》系列作者，深入 Framework 和性能分析 |
| **Trinea** [🌐](https://www.trinea.cn/) | Android 开源项目和技术博客经典，涵盖缓存、性能等 |
| **Dan Lew** [🌐](https://blog.danlew.net/) | RxJava/Android 实用技巧博客，简洁有力 |
| **扔物线（朱凯）** [🌐](https://rengwuxian.com/) [💎](https://juejin.cn/user/2524134386185736) [📡](https://rengwuxian.com/rss/) | Android 开发布道师，Kotlin/自定义 View/Jetpack 影响力极大 |
| **jsonchao** [💎](https://juejin.cn/user/4318537403878167) | Android 性能优化和架构设计，持续产出高质量文章 |
| **霍丙乾 (bennyhuo)** [💎](https://juejin.cn/user/1187128286120631) | Kotlin 布道师，《深入理解 Kotlin 协程》作者 |
| **fundroid（AndroidPub）** [💎](https://juejin.cn/user/3931509309842872) | Android 技术博主，覆盖 Compose、Jetpack、架构 |
| **张可** [🌐](https://zhangke.space/) [📡](https://zhangke.space/feed/) | 独立技术博客，Android 和通用技术话题 |
| **码农明明桑** [🌐](https://isming.me/) [📡](https://isming.me/index.xml) | Android 独立开发者，移动开发技术分享 |
| **BrowserLab (知乎专栏)** [🌐](https://zhuanlan.zhihu.com/browserlab) [📡](https://rss.lilydjwg.me/zhihuzhuanlan/browserlab) | 浏览器与 Web 技术深度分析专栏 |
| **易旭昕 (知乎)** [💙](https://www.zhihu.com/people/rogeryi) | Android 系统开发专家，知乎深度回答 |
| **美团技术团队** [🌐](https://tech.meituan.com/) [📡](https://tech.meituan.com/atom.xml) | 美团官方技术博客，Android/iOS/后端/工程实践 |
| **有赞技术团队** [🌐](https://tech.youzan.com/) [📡](https://tech.youzan.com/rss/) | 有赞官方技术博客，电商技术实践 |
| **腾讯技术工程** 💬 腾讯技术工程 | 腾讯官方技术公众号，大前端和移动端 |
| **小米技术** 💬 小米技术 | 小米官方技术公众号，MIUI/Android 系统开发 |
| **哔哩哔哩技术** 💬 哔哩哔哩技术 | B站官方技术博客，大规模系统架构和移动端 |
| **阿里云开发者** 💬 阿里云开发者 | 阿里云官方技术公众号，云原生和移动开发 |
| **字节跳动技术团队** [💎](https://juejin.cn/user/1838039172387262) | 字节跳动官方技术博客，覆盖 Android、后端、前端、AI |
| **王小二 (B站)** [▶️](https://space.bilibili.com/485954104) | Android 视频教程博主，Framework 和性能优化讲解 |
| **阿豪讲Framework** [💎](https://juejin.cn/user/342703355728382) | 专注于 Android Framework 源码分析 |
| **看雪论坛 Android 安全** [🌐](https://bbs.kanxue.com/forum-161-1.htm?digest=1) | 看雪论坛 Android 安全方向精华帖 |
| **千里马学框架 (CSDN)** [🌐](https://blog.csdn.net/learnframework) [📡](https://rss.csdn.net/learnframework/rss/map) | 专注于 Android Framework 学习的 CSDN 博主 |
| **Seb's Coding Blog** [🌐](https://blog.sellmair.io/) [📡](https://blog.sellmair.io/rss.xml) | Android/Kotlin 技术博客，实践导向 |
| **Zach Klippenstein** [🌐](https://blog.zachklipp.com/) [📡](https://blog.zachklipp.com/rss/) | Android 开发者，Compose 深度技术博客 |
| **P-Y's blog** [🌐](https://blog.p-y.wtf/) [📡](https://blog.p-y.wtf/rss.xml) | Android 开发技术博客 |
| **pl-coding.com** [🌐](https://pl-coding.com/) | Android 开发教程博客，Kotlin 和 Compose |
| **Android Authority Podcast** [🌐](http://www.androidauthority.com/podcast) [📡](https://rss.libsyn.com/shows/62117/destinations/242501.xml) | Android 权威媒体播客，新设备、应用和系统动态 |
| **离青 (字节跳动)** [💎](https://juejin.cn/user/2585702698590472) | 字节跳动 Android 团队，系统级技术分享 |
| **Synacktiv** [🌐](https://synacktiv.com) | 欧洲知名安全研究机构博客，发布高质量Android安全分析文章，包括ADB协议逆向分析等稀缺底层安全内容 |
| **潜龙勿用之化骨龙** [💎](https://juejin.cn/user/2313028195058471) | Android架构设计专家，深度解析Activity通信机制、系统设计哲学，理论与实践结合 |
| **KMP Bits** [📝](https://medium.com/@kmpbits) | Kotlin Multiplatform 实战系列专栏，深度解析 Ktor 客户端配置、Maven Central 发布等生产级 KMP 工程实践 |
| **Santiago Mattiauda** [📝](https://medium.com/@santimattius) | Jetpack Compose 性能优化专家，《Compose Performance 2026: stability as the key lever against jank》系统讲解稳定性与掉帧 |
| **Barbossa Fama** [📝](https://medium.com/@barbossa.fama.dev) | Android 架构深度分析，《AI Is Changing Android Architecture More Than Most Developers Realize》探讨 AI 时代的架构演进 |
| **Andrew Malitchuk** [📝](https://medium.com/@andrew.malitchuk) | Android 折叠屏与 Kotlin Multiplatform 专家，《Foldable Hinge as a Design Element》系列，axiom-sdk 作者 |
| **Koin Blog** [🌐](https://blog.insert-koin.io) | Koin 官方博客，Koin Compiler 1.0 DSL + Annotations 推出，Kotlin 编译时安全依赖注入方案 |
| **Typealias** [🌐](https://typealias.com) | Kotlin 协程深度技术博客，《Prevent Race Conditions in Coroutines》系统讲解 Kotlinx 协程竞态条件识别与防御 |
| **Kotlin Academy** [🌐](https://kt.academy) | Marcin Moskala 创办的 Kotlin 深度技术学习平台，《Kotlin in 3 Minutes》《Future of Mobile》系列高质量教程 |
| **Urja Labs** [🌐](https://urjalabs.in/blog) | Urja Labs 技术博客，《NativeLM P2P Sync》介绍 P2P 同步方案在 LLM 与本地模型中的应用 |
| **John O'Reilly** [🌐](https://johnoreilly.dev) | 资深 Android/KMP 开发者，Confetti 作者，《Confetti + Koog RAG》探讨 Kotlin 生态与 RAG 集成 |
| **Eevis Codes** [🌐](https://eevis.codes/blog) | Android UI 工程师个人博客，《Autofilling in the Blanks》深入解析 Android autofill 框架与最佳实践 |
| **程序员码歌** [💎](https://juejin.cn/user/764915820529831/posts) | AI工具和技能分享专家，热门Android开发技能和工具使用教程 |
| **黄林晴** [💎](https://juejin.cn/user/3985057546510423/posts) 💬 Android技术圈 | Android技术专家，专注于Android新特性分析和架构原理深入解析 |

<a id="androidcommunity"></a>
## 🌐 Android 社区
*周报、论坛、Telegram群* · 7 个源

| 信息源 | 描述 |
|--------|------|
| **Kotlin Weekly** [📬](https://kotlinweekly.net/) | Kotlin 社区英文周报，按期精选语言、Android 和多平台开发文章及开源项目。 |
| **Android Weekly** [📬](https://androidweekly.net/) [📡](https://androidweekly.net/rss.xml) | 英文 Android 与 Kotlin 周报，按期整理开发文章、开源库和工具。 |
| **Android Developer Weekly** [🌐](https://androidweekly.io/) [📡](https://androidweekly.io/rss/) | 中文 Android 开发技术周报，保留往期文章、开源库和开发工具索引。 |
| **r/androiddev** [🌐](https://www.reddit.com/r/androiddev/) | Reddit 上最活跃的 Android 开发社区，讨论和问题解答 |
| **Now in Android** [🌐](https://nowinandroid.libsyn.com/) [📡](https://feeds.libsyn.com/244409/rss) | Google 官方 Android 新闻播客，紧跟平台最新动态 |
| **Android Dev Social** [🌐](https://androiddev.social/) | 面向 Android 开发者的 Mastodon 社区，可浏览讨论或关注开发者。 |
| **Android Engineers** [📬](https://androidengineers.substack.com) | Substack 平台 Android 工程师通讯，《Announcing ADK for Kotlin》专业报道 Android 开发者生态与 AI Agent 进展 |

<a id="ai"></a>
## 🧠 AI & LLM
*模型、端侧推理、评测与 AI 工程实践* · 76 个源

| 信息源 | 描述 |
|--------|------|
| **LiteRT** [🌐](https://developers.google.com/edge/litert) [🐙](https://github.com/google-ai-edge/LiteRT) | Google 的端侧推理运行时，提供模型转换、硬件加速及 Android 集成文档和源码。 |
| **ExecuTorch** [🐙](https://github.com/pytorch/executorch) [🌐](https://docs.pytorch.org/executorch/stable/using-executorch-android.html) | PyTorch 端侧推理框架，Android 文档说明如何集成 AAR、加载模型并从 Java 或 Kotlin 执行推理。 |
| **Anthropic Engineering** [🌐](https://www.anthropic.com/engineering) | Anthropic 工程团队分享模型推理、Agent 设计、开发工具和评测的实现经验。 |
| **SolidUI** [🐙](https://github.com/CloudOrc/SolidUI) | 自然语言生成可视化图表的开源项目，可查阅图表生成、前后端交互的早期实现和示例。 |
| **Prime Intellect Blog** [🌐](https://www.primeintellect.ai/blog) [🔗](https://www.primeintellect.ai/) | Prime Intellect 团队记录强化学习环境、模型训练和 Agent 工具的设计与实验。 |
| **Discovery Loop** [🌐](https://www.discoveryloop.com/) | Discovery Loop 的研究主页，介绍如何用计算实验检验假设、评估结果并迭代。 |
| **Geoffrey Huntley (Ralph loop)** [🌐](https://ghuntley.com/) [📡](https://ghuntley.com/rss/) [𝕏](https://x.com/GeoffreyHuntley) | Ralph loop 提出者，X verified ~8.3 万粉；ghuntley.com 持续写 agent loop、自动移植、software factory、cognitive security 等，RSS 可用。被 Armin 等引用为 harness-level loop 的早期实践源头，是 AI coding 工作流方法论的一手账号。 |
| **Armin Ronacher (mitsuhiko)** [🌐](https://lucumr.pocoo.org/) [📡](https://lucumr.pocoo.org/feed.atom) [𝕏](https://x.com/mitsuhiko) [🐙](https://github.com/mitsuhiko) [🔗](https://ronacher.eu) | Flask 作者、前 Sentry 工程负责人，现 Earendil；X verified ~8.3 万粉。个人博客 lucumr.pocoo.org 近月高频输出 agent harness/loop 工程文化（The Coming Loop、The Tower Keeps Rising、Better Models: Worse Tools），附 Atom feed，是 2026 agentic engineering 讨论的一手源头。 |
| **卡颂** [🐙](https://github.com/BetaSu) [𝕏](https://x.com/kasong2048) | 《React 设计原理》作者，分享前端框架实现、AI 编程与开发工具实践。 |
| **yibie (GTD study)** [𝕏](https://x.com/yibie) [🌐](http://www.gtdstudy.com) | verified AI Agent 工程文化策展型账号，串联 Armin Ronacher（即将到来的 Loop）、Dan McKinley（选择无聊的技术）、Ethan Mollick（AI 太阳能曲线）、swyx（Jevons 悖论 + Agent）、Lisp 100 行 Agent 等关键文本并补上下文，gtdstudy.com 个人站点含读书笔记与 Agent 哲学 |
| **铁锤人 (lxfater)** [𝕏](https://x.com/lxfater) [🌐](https://www.lxfater.com) [🐙](https://github.com/lxfater) | 独立创业者 + 前端插件/AI 工具开发者，10.3 万粉、verified，github 维护 inpaint-web（5.9K star）/ Awesome-GPTs / BilibiliSummary 等多个开源项目，lxfater.com 提供 AI 编程 + 独立开发咨询服务 |
| **Ali Taha** [🐙](https://github.com/AliesTaha) | Ali Taha 的开源项目主页，关注模型推理性能和机器学习工程。 |
| **MateMatt (mate_mattt)** [𝕏](https://x.com/mate_mattt) [🌐](https://matematt.com) [🐙](https://github.com/mate-matt) | 百度工程师（skills.baidu / comate.baidu 背景），verified，持续输出 Agent Runtime / Hermes / LangGraph / Pi-Agent / Vector DB 系列工程深度拆解，matematt.com 主页 + github.com/mate-matt 维护 4 个活跃 OSS |
| **SagaSu (sujingshen)** [𝕏](https://x.com/sujingshen) [🌐](https://www.sagasu.art/) | 产品人 × AI 实践者，sagasu.art 博客连载「AI 时代的编码新范式」9 篇系列（Spec-Driven Development），附加 X-Ray 晚报 + HN 战略雷达每日 AI 情报，主张「spec 是 Agent 的执行协议而非 PRD」 |
| **Yanhua (yanhua1010)** [𝕏](https://x.com/yanhua1010) [🌐](https://www.yanhua.dev/) | 8 年后端经验，AI 创业者 / 独立开发者 / 全栈工程师，3.3 万粉丝、verified，yanhua.dev 博客持续连载 Harness Engineering、Claude Code Skills、Karpathy 等深度系列，是国内 AI Coding 工程实践的高质量中文源 |
| **Harrison Chase (hwchase17)** [𝕏](https://x.com/hwchase17) [🌐](https://blog.langchain.dev/) | LangChain 联合创始人兼 CEO，11.7 万粉丝、verified，长期输出 AI Agent / LangGraph / LangMem / DeepAgents 等框架设计理念，是 LLM 应用工程领域事实标准的核心定义者 |
| **ClaudeDevs (Anthropic 开发者官方)** [𝕏](https://x.com/ClaudeDevs) [🌐](https://claude.com/blog) | Anthropic 官方开发者账号，56 万粉丝、verified，发布 Claude 模型能力、Claude Code 工具链与 Claude Managed Agents 工程实践，是 Claude 平台功能更新的第一手权威源 |
| **苍何 (canghe)** [𝕏](https://x.com/canghe) [🌐](https://canghe.ai) | 前阿里工程师、Microsoft MVP，AI Builder / 开源创作者，主攻 Agent、Skills、MCP 与 AI-native 产品，个人主页 canghe.ai 汇总了产品/社群/深度内容 |
| **Avi Chawla (_avichawla)** [𝕏](https://x.com/_avichawla) [📬](https://www.dailydoseofds.com/) | Daily Dose of DS 联合创始人，IIT Varanasi 校友，长期输出 DS/ML/LLM/RAG 教程与 Claude Code 命令速查等 AI 工程实践 |
| **AnatoliKopadze** [𝕏](https://x.com/AnatoliKopadze) [🔗](https://t.me/kopadzemp) | AI loops 架构专家，专注大型 AI 工程模式研究 |
| **Rahul** [𝕏](https://x.com/sairahul1) | AI 工程实践专家，专注于 Loop 架构设计，研究大型 AI 工程模式 |
| **Geek Lite** [𝕏](https://x.com/QingQ77) | Claude Code实战命令专家，精选分享/loop、/goal、/schedule等最佳实践命令，可直接复制使用 |
| **ninthbit_ai** [𝕏](https://x.com/ninthbit_ai) | AI 编程工具领域专家，分享 Pi 配置和开发实践 |
| **Xudong07452910** [𝕏](https://x.com/Xudong07452910) | Codex 案例驱动网络优化技巧专家，分享真实案例驱动的 AI 使用方法 |
| **巧摸博客** [🌐](https://blog.qiaomu.ai) | 专注 AI Agent Harness 工程的独立博客，文章《Agent Harness：让AI从聊天机器人变成真正的智能体》深入系统化，涵盖 Claude Code/OpenAI/LangChain/CrewAI 等框架对比 |
| **深度解析 Claude Code 系列** [🐙](https://github.com/lintsinghua/claude-code-book) | 42万字 Claude Code 架构深度剖析系列，PDF版本见 lintsinghua/claude-code-book，从 Prompt/Context/Harness 三个维度解析 AI Coding Agent 工程实践 |
| **realCaigu** [𝕏](https://x.com/realCaigu) | 专注 AI Agent 开发方法论，Codex 正确使用方式专家，目标导向的工作流实践者 |
| **xiaogaifun** [𝕏](https://x.com/xiaogaifun) | Harness 工程专家，AI Agent 稳定性框架深度解析，IBM 工程师 Tejas Kumar 演讲解读 |
| **Fragmented Podcast** [🌐](https://fragmentedpodcast.com/) [🎙️](https://feeds.simplecast.com/LpAGSLnY) | 从 Android 开发起家的工程师播客，近年的节目讨论 AI 编程工具与开发工作流，早期 Android 访谈仍可收听。 |
| **Awesome AI Field Notes** [🐙](https://github.com/Gracker/awesome-ai-field-notes) | Gracker 维护的 AI 信息导航，按模型、Agent、开发工具和研究主题整理来源。 |
| **Google Research Blog** [🌐](https://research.google/blog/) | Google Research 发布研究方法、实验结果和系统实现的官方博客。 |
| **OpenAI News** [🌐](https://openai.com/news/) | OpenAI 的研究、产品和工程公告。 |
| **Anthropic Newsroom** [🌐](https://www.anthropic.com/news) | Anthropic 官方新闻，发布 Claude 产品、研究和政策动态。 |
| **Lilian Weng** [🌐](https://lilianweng.github.io/) [📡](https://lilianweng.github.io/index.xml) | AI 领域经典技术博客，深入浅出讲解 LLM、Agent、RL 等核心概念 |
| **Hugging Face Blog** [🌐](https://huggingface.co/blog) | 开源 ML 社区核心博客，模型、数据集、Transformers 最新动态 |
| **Simon Willison** [🌐](https://simonwillison.net/) [📡](https://simonwillison.net/atom/everything/) | LLM 实战领域最活跃的博主之一，每天产出高质量技术笔记 |
| **The Batch** [🌐](https://www.deeplearning.ai/the-batch/) [📬](https://www.deeplearning.ai/the-batch/) | Andrew Ng 的 AI 周刊，面向从业者的 AI 新闻和深度解读 |
| **AI Supremacy** [🌐](https://aisupremacy.substack.com/) [📬](https://aisupremacy.substack.com/) | AI 领域深度 Newsletter，追踪行业动态和技术趋势 |
| **Google DeepMind Blog** [🌐](https://deepmind.google/blog/) | Google DeepMind 官方研究博客，AI 前沿突破 |
| **Sam Altman Blog** [🌐](https://blog.samaltman.com/) [📡](https://blog.samaltman.com/posts.atom) | OpenAI CEO 官方博客 |
| **Chip Huyen** [🌐](https://huyenchip.com/) [📡](https://huyenchip.com/feed.xml) | ML 工程专家，Stanford 讲师，《Designing ML Systems》作者 |
| **seanguo** 💬 seanguo | 公众号「seanguo」，发布Agentic Engineering实践文章，深度分享Claude Code+自定义Skill/MCP工具链在后台开发中的落地 |
| **Sam Henri Gold** [🌐](https://samhenri.gold) | 设计师 Sam Henri Gold 的个人博客，深度讨论 AI 与设计系统交叉领域，Claude Design 评论文章质量极高，视角独特 |
| **Dwarkesh Patel Podcast** [🌐](https://www.dwarkesh.com/) [📡](https://www.dwarkesh.com/feed) | Dwarkesh Patel 的长篇访谈，含 AI 研究者对模型训练、算力和评测的讨论。 |
| **Peter Yang** [𝕏](https://x.com/petergyang) | AI 内容创作者，Claude Skills 教程专家，5 步给 Skills 加自评分与记忆，让 AI 工具越用越贴合个人工作流 |
| **Cat Wu (Anthropic)** [𝕏](https://x.com/_catwu) | Anthropic 数据团队工程师，公开 Claude + Skills 把 95% 业务分析自动化实战（准确率 21%→95%），企业级 LLM 工程模板 |
| **MiniMax AI** [𝕏](https://x.com/MiniMax_AI) | MiniMax 官方 X 账号，端到端语音链路 M3 + Speech 2.8 Turbo，sub-250ms 延迟支持 40+ 语言，实时对话 Agent 流水线参考 |
| **Sam Altman** [𝕏](https://x.com/sama) | OpenAI CEO，亲自转发 Codex Sites 等产品发布，对 AGI/前沿 AI 战略与产品方向有第一手权威信号 |
| **Demis Hassabis** [𝕏](https://x.com/demishassabis) | Google DeepMind CEO + Nobel 奖得主，发布 Gemma 4 12B 等开源模型信号，AGI/前沿研究第一手信源 |
| **chopratejas/headroom** [🐙](https://github.com/chopratejas/headroom) | GitHub Trending 周榜，LLM Token 优化工具，自动压缩上下文以降低 API 成本与延迟 |
| **supermemoryai/supermemory** [🐙](https://github.com/supermemoryai/supermemory) | GitHub Trending 周榜，AI 应用的持久记忆层基础设施，支持跨会话/跨工具的上下文记忆与检索 |
| **revfactory/harness** [🐙](https://github.com/revfactory/harness) | GitHub Trending 周榜，Harness Engineering 工程化框架，模型外层基础设施（工具注册表/护栏/验证等）参考实现 |
| **NousResearch/hermes-agent** [🐙](https://github.com/NousResearch/hermes-agent) | GitHub Trending 周榜，Nous Research 推出的 Hermes Agent 框架，Hermes 系列 LLM 的 Agent 集成方案 |
| **lfnovo/open-notebook** [🐙](https://github.com/lfnovo/open-notebook) | GitHub Trending 周榜，开源 AI 笔记本工具，支持多模型接入与本地知识库管理，NotebookLM 开源替代品 |
| **EveryInc/compound-engineering-plugin** [🐙](https://github.com/EveryInc/compound-engineering-plugin) | GitHub Trending 周榜，复合工程（Compound Engineering）插件，AI 时代工程实践自动化工具链 |
| **karpathy** [𝕏](https://x.com/karpathy) | AI 领域传奇人物，深度学习专家，技术分享极具价值，深度学习教育与 LLM 训练实践第一手信号 |
| **hardmaru** [𝕏](https://x.com/hardmaru) | AI 模型优化与架构研究专家，专注于模型训练与推理优化 |
| **Bohu (bohutang.me)** [🌐](https://bohutang.me) [𝕏](https://x.com/BohuTANG) | Bohu 的技术博客，记录数据库工程、可观测性和 Agent 评测实践。 |
| **Lance Martin (@RLanceMartin)** [𝕏](https://x.com/RLanceMartin) | Anthropic 研究员，分享 Fable 5 self-correction loops 和 memory 设计实战技巧，《Designing loops with Fable 5》深度长文作者 |
| **yage.ai (grapeot 博客)** [🌐](https://yage.ai) [𝕏](https://x.com/grapeot) | grapeot 的个人技术博客，记录多模态模型、AI 工具和工程实验。 |
| **Jon Ready (jonready.com)** [🌐](https://jonready.com/blog/) | 深度分析 AI 模型供应链风险，首篇爆款《Claude Fable5 隐形降质：被允许在你不察觉时破坏你的应用》揭示 Anthropic 前端 AI 开发的不可见 steering vectors/PEFT 限制 |
| **One Useful Thing (Ethan Mollick)** [🌐](https://www.oneusefulthing.org) | Wharton 教授 Ethan Mollick 的 AI 产品体验评测权威博客，实测 Fable 5 自主执行多页规格说明书级任务超过十小时，模型自主启动对抗性代理验证研究 |
| **jeremyphoward** [𝕏](https://x.com/jeremyphoward) | 高效注意力机制研究专家，LLM效率优化领域重要贡献者 |
| **gdb** [𝕏](https://x.com/gdb) | 高效注意力机制研究专家，AI模型效率优化领域重要贡献者 |
| **0xCodez** [𝕏](https://x.com/0xCodez) | Loop Engineering专家，分享从提示词设计者到系统设计师的14步路线图，深入分析AI Agent工程实践 |
| **cellinlab** [𝕏](https://x.com/cellinlab) | Loop Engineering核心组件深度解析，详细阐述构建自主系统的五个核心组件（Automations、Worktrees、Skills、Connectors、Sub-agents） |
| **fchollet** [𝕏](https://x.com/fchollet) | Keras框架作者，深度学习优化研究者 |
| **ylecun** [𝕏](https://x.com/ylecun) | 深度学习先驱，专注于计算效率优化和大规模模型应用 |
| **kevinsxu** [𝕏](https://x.com/kevinsxu) | 开源AI的必要性与重要性分析，反对禁止开源AI的观点 |
| **PastAGI** [🌐](https://pastagi.com) [📡](https://pastagi.com/rss.xml) | 面向 AI 开发者的英文博客，讨论模型评测、推理成本和工程取舍，提供 RSS。 |
| **AI Weekly** [📬](https://aiweekly.co/) [📡](https://aiweekly.co/feed) | 英文 AI 通讯，按期整理模型研究、工程应用和行业动态，提供 RSS。 |
| **Lynx 的技术博客 · 深度研究** [🌐](https://blog.lynxflow.co/categories/deep-research/) | 中文技术专栏，记录 LoRA 微调、模型生成结构化 JSON 的评测和编程助手自动操作浏览器的实验。 |
| **Alook** [🐙](https://github.com/alookai/alook) [🌐](https://alook.ai/) [📡](https://github.com/alookai/alook/releases.atom) | 将本机运行的 Claude Code、Codex 等编程助手接入团队共享频道。源码包含消息路由和不同命令行工具的适配实现。 |
| **pi-n** [🐙](https://github.com/zhexusun10/pi-n) [📡](https://github.com/zhexusun10/pi-n/releases.atom) | 基于 Pi 的本地编程工作台。源码和测试展示如何精简系统提示词、按任务依赖传递工作区变更，并在审查后局部返工。 |
| **AI Pricing MCP & Error Reference** [🐙](https://github.com/suzhe-ai/ai-pricing-mcp) [📡](https://github.com/suzhe-ai/ai-pricing-mcp/releases.atom) | 第三方 MCP 示例，展示模型 API 费用估算、提示缓存成本计算和错误信息分类。部分费率写在代码中，分类可能误判，结果含商业推广链接。 |
| **The Late Edition** [🌐](https://lidnight.app/en/intel/coding/) [🐙](https://github.com/whereisdw/claude-code-breaking-changes) [📡](https://lidnight.app/intel/feed-en.xml) | 追踪 Claude Code、Codex、Gemini CLI 等工具的版本变化，链接上游发布说明。提供 Claude Code 变更数据和全站英文 Atom。 |

<a id="generaltech"></a>
## 💻 优质技术博客
*通用技术、架构、工程实践* · 47 个源

| 信息源 | 描述 |
|--------|------|
| **The Gradle Blog** [🌐](https://blog.gradle.org/) | Gradle 团队记录构建缓存、配置阶段、版本迁移与构建性能实践。 |
| **Jake Blog** [🌐](https://jaketao.com/blog) [📡](https://jaketao.com/feed) | 中文开发笔记，讨论 SQL 查询计划、数据库索引和 Transformer 注意力机制。 |
| **菜鸟的成长手册** [🐙](https://github.com/cubxxw/awesome-cs-cloudnative-blockchain) | 按主题整理的中文学习笔记和示例，包含 Go、Docker、Kubernetes 与软件工程。 |
| **酷壳 CoolShell** [🌐](https://coolshell.cn/) [📡](https://coolshell.cn/feed) | 中文技术博客天花板，系统设计、编程思维、职业发展 |
| **阮一峰的网络日志** [🌐](https://www.ruanyifeng.com/) [📡](https://feeds.feedburner.com/ruanyifeng) | 持续 20 年的技术写作，ES6 标准入门作者，涉猎广泛 |
| **云风的 BLOG** [🌐](https://blog.codingnow.com/) [📡](https://blog.codingnow.com/atom.xml) | 游戏引擎开发者，底层编程、C/C++、图形学，技术深度极高 |
| **鸟哥 (Laruence)** [🌐](https://www.laruence.com/) [📡](https://www.laruence.com/feed) | PHP/HHVM/PHPNG 核心开发者，深入底层的技术分享 |
| **Martin Fowler** [🌐](https://martinfowler.com/) | 软件架构大师博客，微服务、重构、设计模式等经典文章 |
| **Dan Abramov** [🌐](https://overreacted.io/) [📡](https://overreacted.io/rss.xml) | React 核心团队成员，Overreacted 博客，深度技术文章 |
| **Julia Evans** [🌐](https://jvns.ca/) [📡](https://jvns.ca/atom.xml) | 技术漫画博主，用 zine 形式讲解网络、Linux、Git 等概念 |
| **The Pragmatic Engineer** [🌐](https://blog.pragmaticengineer.com/) [📬](https://blog.pragmaticengineer.com/) | 大厂工程实践、技术管理、行业洞察，Substack 顶流技术 Newsletter |
| **High Scalability** [🌐](https://highscalability.com/) | 大规模系统架构案例分析，学习顶级公司的架构设计 |
| **Joel on Software** [🌐](https://www.joelonsoftware.com/) | 软件开发博客开山鼻祖，Stack Overflow 联合创始人的经典文章 |
| **Klotz** [🌐](https://klotz.me/) | Chrome DevTools 团队博客，前端性能和调试技巧 |
| **Addy Osmani** [🌐](https://addyosmani.com/) [🐙](https://github.com/addyosmani) | Chrome 团队成员，Web 性能专家，《JavaScript 设计模式》作者 |
| **Alex Russell** [🌐](https://infrequently.org/) | Web 标准推动者，深入分析 Web 性能和浏览器生态问题 |
| **Raye's Journey** [🌐](https://rayepeng.net/) [📡](https://rayepeng.net/feed.xml) | 技术和安全博客，内容质量高 |
| **豌豆花下猫** [🌐](https://pythoncat.top/) [📡](https://pythoncat.top/rss.xml) | Python 技术博客，内容质量高 |
| **月光博客** [🌐](https://www.williamlong.info/) [📡](https://www.williamlong.info/rss.xml) | 中文老牌科技博客，互联网观察 |
| **Owen的博客** [🌐](https://www.owenyoung.com/) [📡](https://www.owenyoung.com/atom.xml) | 独立开发者博客，工具和效率 |
| **Hi, DIYgod** [🌐](https://diygod.cc/) [📡](https://diygod.cc/feed) | RSSHub 作者，前端和开源贡献 |
| **Sukka's Blog** [🌐](https://blog.skk.moe/) [📡](https://blog.skk.moe/atom.xml) | 前端和 Web 性能，技术深度好 |
| **云谦的博客** [🌐](https://sorrycc.com/) | 前端开发者，Umi.js 作者 |
| **宝玉的分享** [🌐](https://baoyu.io/) [📡](https://s.baoyu.io/feed.xml) | AI 和技术分享博客 |
| **Limboy** [🌐](https://limboy.me/) [📡](https://limboy.me/rss.xml) | 移动端技术专家，iOS 和跨平台 |
| **Frost's Blog** [🌐](https://frostming.com/) [📡](https://frostming.com/feed.xml) | Python 开发者，MVP 和开源贡献 |
| **HackerNews 每日摘要** [🌐](https://www.supertechfans.com/cn/) [📡](https://www.supertechfans.com/cn/index.xml) | Hacker News 中文摘要翻译 |
| **Techmeme** [🌐](https://www.techmeme.com/) [📡](https://www.techmeme.com/feed.xml) | 科技新闻聚合器，行业必读 |
| **潮流周刊** [🌐](https://weekly.tw93.fun/) [📡](https://weekly.tw93.fun/rss.xml) | Tw93 的科技和潮流周刊 |
| **Melting Asphalt** [🌐](https://meltingasphalt.com/) [📡](http://feeds.feedburner.com/MeltingAsphalt) | Andy Matuschak 深度思考博客，学习科学和工具设计 |
| **Nicholas Carlini** [🌐](https://nicholas.carlini.com/) [📡](https://nicholas.carlini.com/writing/feed.xml) | 机器学习安全研究员，技术博客深度极高 |
| **Michael Nielsen’s Notebook** [🌐](https://michaelnotebook.com/) | Michael Nielsen 的研究笔记，主题包括计算、量子信息、研究工具和科学方法。 |
| **Wait But Why** [🌐](https://waitbutwhy.com/) [📡](https://waitbutwhy.com/feed) | 深度长文博客，用漫画解释复杂概念 |
| **Steph Ango** [🌐](https://stephango.com/) [📡](https://stephango.com/feed.xml) | Obsidian CEO，产品和设计博客 |
| **Paul Graham Essays** [🌐](https://paulgraham.com/articles.html) [📡](https://rsshub.imlg.co/paulgraham/articles) | Y Combinator 联合创始人，创业和技术随笔 |
| **David Perell** [🌐](https://perell.com/) [📡](https://perell.com/feed/) | 写作和思想博客 |
| **Aeon** [🌐](https://aeon.co/) [📡](https://aeon.co/feed.rss) | 深度思想杂志，哲学、科学、文化 |
| **Scott H Young** [🌐](https://www.scotthyoung.com/blog/) [📡](https://www.scotthyoung.com/blog/feed/) | 学习方法论和效率博客，MIT Challenge 作者 |
| **Rest of World** [🌐](https://restofworld.org/) [📡](https://restofworld.org/feed/latest) | 全球科技报道，聚焦新兴市场 |
| **Aarush Gupta (aarushgupta.io)** [🌐](https://aarushgupta.io) | FPGA 2026 最佳论文作者，KAN on FPGA 实现纳秒级 ML 推理，硬件 × ML 交叉领域深度博客 |
| **OpenCV Official Blog** [🌐](https://opencv.org/blog/) | OpenCV 官方博客，OpenCV 5 二十年来最重要版本发布：DNN 引擎完全重写，ONNX 算子覆盖率从 22% 跃升至 80%+，支持内置 LLM/VLM 推理 |
| **Randy's Blog** [🌐](https://lutaonan.com/) [📡](https://lutaonan.com/rss.xml) | Randy 的个人博客，记录独立产品、浏览器扩展、前端工程和 AI 辅助编程。 |
| **恋猫de小郭** [💎](https://juejin.cn/user/817692379985752/posts) | AI和开发工具专家，跨平台框架对比和IDE未来趋势分析 |
| **zuogl448** [𝕏](https://x.com/zuogl448) [🐙](https://github.com/zuogl/Markdown-Paste-Helper) | 多平台发布工具专家，Chrome插件开发者，分享自动化文章发布和跨平台内容处理技术 |
| **geekbb** [𝕏](https://x.com/geekbb) | Cloudflare客户端开发者，Swift/SwiftUI实现OAuth登录，域名和DNS管理工具专家 |
| **Thoughtworks 技术博客** [🌐](https://www.thoughtworks.com/zh-cn/insights/blog) | Thoughtworks 中文技术文章，涵盖软件架构、工程实践和技术组织经验。 |
| **X 破茧 · 软件开发** [🌐](https://articles.xdecocoon.com/industries/软件开发/) [🐙](https://github.com/AprogrammingEnthusiast/xdecocoon) | 按收藏量整理 X 上的软件工程长文，涵盖代码审查和 Agent 评测。提供中英文 AI 辅助摘要、作者、日期及原文链接。 |

<a id="tools"></a>
## 🛠 开发工具
*性能分析、调试、开发效率工具* · 36 个源

| 信息源 | 描述 |
|--------|------|
| **x-crawl** [🐙](https://github.com/coder-hxl/x-crawl) [🌐](https://coder-hxl.github.io/x-crawl/) | Node.js 网页数据处理库，项目文档展示如何结合 Ollama 或 OpenAI，从网页内容提取所需字段。 |
| **SmartPerfetto** [🐙](https://github.com/Gracker/SmartPerfetto) | 面向 Perfetto trace 的 AI 辅助分析工具，通过网页或 CLI 查询轨迹、对比记录并生成有证据可查的报告。 |
| **Perfetto Skills** [🐙](https://github.com/Gracker/Perfetto-Skills) | 供编码助手读取的 Perfetto 分析技能，包含针对 Android、Linux 和 Chromium trace 的查询和分析指引。 |
| **Perfetto Tools** [🐙](https://github.com/Gracker/perfetto-tools) | Android trace 采集脚本与测量示例，覆盖 Perfetto 配置、FPS 统计和 Simpleperf 采样。 |
| **Model Context Protocol** [🌐](https://modelcontextprotocol.io/docs/) | MCP 官方文档，从客户端、服务端和工具的基本概念进入协议规范及 SDK。 |
| **Verdroid** [🐙](https://github.com/chr243/Verdroid) | 用 Kotlin 和 Compose 编写的 Android Agent 客户端，模型请求发往云端提供商，工具在手机上执行，可查阅文件与 MCP 集成源码。 |
| **MCPX 网页接入 Windows 中文指南** [🐙](https://github.com/Anagnoraxis/mcpx-web-local-guide) | 第三方维护的 MCPX 接入教程，包含 Windows 配置、示例和排错。仓库注明了已验证步骤和仍待验证的环境。 |
| **mattpocock/skills** [🐙](https://github.com/mattpocock/skills) [📬](https://www.aihero.dev/s/skills-newsletter) | Matt Pocock 日常工程 agent skills 仓库（含 grill-me/grilling 需求对齐 primitive）；小而可组合、跨模型，是 skill 工程与苏格拉底式需求压力测试的稳定源。 |
| **Prime Agent** [🐙](https://github.com/PrimeIntellect-ai/prime-agent) | 开源 self-improving RLM coding agent（MIT）：IPython 程序化工具面、Continual Harness CRUD、/refine 可回滚自改、A2A 核家族；README 明确非安全沙箱，适合对照 Hermes skill 门禁。 |
| **AGENTS.md** [🌐](https://agents.md/) [🐙](https://github.com/agentsmd/agents.md) | 面向 coding agent 的开放指令格式与规范主页；约定仓库级 AGENTS.md 的职责边界、跨工具兼容（Codex/Jules/Aider/goose 等），是 agent harness 工程的稳定参考源。 |
| **DannyMac180/sol-advisor** [🐙](https://github.com/DannyMac180/sol-advisor) [📬](https://attentionheads.substack.com) | Codex-native 多 Agent 编码编排插件，把架构、实现和干净上下文复查拆成明确职责，README 对安装、路由证据和验收边界写得具体。 |
| **GitHub Changelog** [🌐](https://github.blog/changelog/) | GitHub 官方产品变更日志，覆盖 Copilot、Actions、CodeQL、npm 与企业治理能力更新，适合跟踪开发工具和 Agent 平台策略变化。 |
| **LeakCanary** [🐙](https://github.com/square/leakcanary) [🌐](https://square.github.io/leakcanary/) | Android 内存泄漏检测神器，开发阶段自动发现内存问题 |
| **Booster** [🐙](https://github.com/didi/booster) | 滴滴开源的性能优化框架，支持多维度性能检测 |
| **Android Studio Profiler** [🌐](https://developer.android.com/studio/profile) | 集成在 Android Studio 中的 CPU/内存/网络性能分析器 |
| **SimplePerf** [🌐](https://developer.android.com/ndk/guides/simpleperf) [🐙](https://android.googlesource.com/platform/system/extras/+/refs/heads/main/simpleperf/) | Android 原生代码性能分析工具，支持 CPU profiling 和事件追踪 |
| **Android Debug Bridge (ADB)** [🌐](https://developer.android.com/tools/adb) | Android 调试核心工具，设备通信、应用安装、日志抓取 |
| **Friends-Circle Demo APKs** [🐙](https://github.com/Gracker/Friends-Circle-Demo-Apks-For-Power-and-Performance-Test) | 性能功耗测试基准 App，包含启动、切换、列表滑动等场景，配合博客文章使用 |
| **Friends-Circle Flutter Demo** [🐙](https://github.com/Gracker/Friends-Circle-Demo-Flutter-Apks-For-Power-and-Performance-Test) | Flutter 版朋友圈性能测试 Demo，对比 Flutter 与原生性能差异 |
| **Android App Memory Analysis** [🐙](https://github.com/Gracker/Android-App-Memory-Analysis) | Android 内存分析工具，辅助博客内存优化系列文章 |
| **TraceFix** [🐙](https://github.com/Gracker/TraceFix) | Android Systrace 插件，基于 ASM 和 Gradle 自动注入 Trace Tag |
| **Perfetto AutoPin for Chrome** [🐙](https://github.com/Gracker/Perfetto-AutoPin-For-Chrome) | Chrome 插件，自动 Pin Perfetto 关键事件，提升 Trace 分析效率 |
| **SystraceAnalysis** [🐙](https://github.com/Gracker/SystraceAnalysis) | Systrace/FTrace 自动分析工具 |
| **PhotoEditor SDK Blog** [🌐](https://photoeditorsdk.com/) [🔗](https://docs.img.ly/) | Technical blog for IMG.LY's PhotoEditor SDK, providing comprehensive guides and documentation for Android developers. Covers integration, custom UI development, photo editing tools, filters, and performance optimization for Android applications. |
| **PerCetto (olvaffe/percetto)** [🐙](https://github.com/olvaffe/percetto) | C语言原生Perfetto SDK wrapper，提供完整的Perfetto trace协议支持，是Perfetto生态的核心底层组件，源码质量极高 |
| **SoloX** [🐙](https://github.com/smart-test-ti/SoloX) | Android/iOS实时性能采集工具，支持帧率、CPU、内存等多维度指标，跨平台覆盖，适合移动端性能监控场景 |
| **PerfSuite Android** [🐙](https://github.com/bookingcom/perfsuite-android) | Booking.com开源的线上轻量性能指标采集SDK，面向生产环境监控，与Perfetto形成抓取→监控的互补 |
| **perfetto-mcp** [🐙](https://github.com/antarikshc/perfetto-mcp) | MCP协议NL→SQL Perfetto分析工具，用自然语言查询trace，开创性地将LLM引入Perfetto分析流程 |
| **adbutils** [🐙](https://github.com/openatx/adbutils) | openatx生态核心Python库，ADB Server协议完整实现，活跃度高，是构建Android自动化工具的基础依赖 |
| **adb_shell** [🐙](https://github.com/JeffLIrion/adb_shell) | 纯Python ADB协议实现，支持USB直连模式，提供了adbutils之外的另一种选择，适合无adb binary环境的自动化场景 |
| **Android Debug MCP** [🐙](https://github.com/lukelmouse-github/android-debug-mcp) | MCP 协议的 Android 运行时调试工具，让 AI Agent 直接读写 Activity 栈、View 树、内存快照、logcat 等运行期状态 |
| **harmony-next.skills** [🐙](https://github.com/linhay/harmony-next.skills) | 面向 AI 编程助手的 HarmonyOS NEXT 开发者技能包，提供本地 ArkTS/ArkUI/API 参考、DevEco/Emulator/HDC 自动化、UI/UX 审计和 smoke test 模板 |
| **Oh My Android** [🐙](https://github.com/ateymoori/oh-my-android) [🌐](https://royan.se/work/oh-my-android/) | macOS 上的 Android 模拟器控制面板，可切换字体缩放、RTL、TalkBack 和网络条件，通过 Layout Inspector 查看布局，并提供 MCP 接口。 |
| **LogBrew** [🐙](https://github.com/LogBrewCo/sdk/tree/main/kotlin/logbrew-kotlin) [🌐](https://docs.logbrew.co/guides/android) | 应用监控、错误追踪、日志与分布式链路追踪平台。提供 MIT 开源 Kotlin/Android SDK 与崩溃/ANR 上报指南，React Native 支持 Android 原生崩溃捕获，并通过托管 MCP 服务器 https://logbrew.co/mcp 让 AI 编程助手排查生产问题。免费额度每月含 10 万条错误和 50 GB 日志，无需绑卡。 |
| **DroidXRay** [🐙](https://github.com/XueHua-s/DroidXRay) [🌐](https://droidxray.pages.dev/zh/) [📡](https://github.com/XueHua-s/DroidXRay/releases.atom) | Android 应用进程内调试工具，在调试包中通过浏览器或 MCP 查看 OkHttp 请求、模拟响应、查询 SQLite 数据和检查 Compose 语义树。 |
| **Appcanto** [🌐](https://appcanto.com/en) [🐙](https://github.com/Younkyum/appcanto-mcp) | 面向 Android 与 iOS 独立开发者的应用营收、结算日历、ASO 排名与只读远程 MCP（https://api.appcanto.com/mcp）平台。统一接入 Google Play Console、App Store Connect、AdMob、AdSense 与 GA4，提供 21 个 MCP 工具（12 个只读分析 + 9 个管理）供 Claude Code 和 Cursor 通过 Personal Bearer token（act_...）查询数据，无需在本地保存商店后台密钥；提供免费版（$0）及 Pro/Max 付费方案与免登录网页手续费/结算计算器。 |

---

## 推荐信息源

欢迎在 [Issues](https://github.com/Gracker/awesome-android-ai-dev-sources/issues) 推荐作者、博客、项目或订阅源。请附稳定入口，说明适合哪类开发者、能从中读到什么；有 RSS 或 Atom 时可以一并提供。

提交 PR 时请更新 [结构化目录](data/entries.json)，并在仓库根目录运行 `python3 process_candidates.py` 重新生成 README。直接编辑 README 的内容会在下次生成时被覆盖。

## 自动化说明

Dev-Radar 的候选队列位于 [data/candidates.json](data/candidates.json)。同一脚本负责处理候选、去重和生成目录。README 及其徽章只统计有稳定入口、分类、来源描述且质量评分至少为 4 的可展示条目。

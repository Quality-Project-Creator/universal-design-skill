# 技术栈选型参考

> 这是本 Skill 中**唯一允许出现框架、平台名与官方链接**的文档：它回答"在什么约束下，先看哪个栈"，不回答"什么最好"。本文是选型参考，不是强制标准；与更具体场景的文档冲突时（如 [数据-01 数据可视化](../03-data-and-ai/01-data-viz.md)、[专业-01 命令行界面设计](../04-professional/01-cli.md)），以具体文档的判断为准。
>
> 先看约束，再看默认顺序。默认项只在约束都满足时才成立，不满足就沿决策规则下移。技术栈版本以目标项目锁定的版本为准，本文不承诺具体版本号。

## 使用方式

1. 从用户请求与现有代码中提取“决策输入”；缺失项用默认值，并在输出中标注“假设”。
2. 按产品形态进入对应小节；桌面端按 GPUI → Tauri → Electron 逐项验证门槛，不要跳过排除条件。
3. 用“选型输出模板”给出候选、淘汰理由、代码复用边界与待验证风险。
4. 每个默认项都要能对应到一条约束或实测结果；无法对应时，不要把它写成结论。

## 核心原则

- **约束先行。** 先锁定部署目标、包体与启动时间、离线与合规、SSR/SEO，再谈框架；反过来做，等于让工具挑需求。
- **现有代码与维护状态优先于跑分。** 能复用现有代码、仍在发版、升级路径清晰的栈，胜过基准测试高一点的栈；不要为了排名重写已有工程。
- **生态与维护是硬指标。** 看是否仍在发版、有无基金会或商业支持；停更、生态分裂的项目，再有前景也不进默认位。
- **性能按真实瓶颈算。** 内容站看首屏与 JS 体积，CLI 看冷启动与二进制大小，桌面看输入延迟与常驻内存；没有指标的性能讨论只是在选阵营。
- **可访问性是基线，不是加分项。** 选型时就要确认框架能否产出语义结构、是否支持键盘与读屏；事后补一个不可访问的自绘引擎，代价常常超过换栈。
- **退出成本要计入。** 优先标准平台能力与可替换的库，别把路由、缓存、进程模型绑死在单一厂商或单一运行时上。
- **默认最小。** 原生能力、标准库或已装依赖够用，就不引入新框架；引入的每一层都要对应到它替代的自研成本。
- **输入不足时用默认假设，不要虚构项目条件。** 未说明现有语言时按“无既有代码”处理；未说明维护能力时按“最低维护能力”处理；把假设写进输出，便于用户纠正。

## 决策输入

选型前先确认这些事实；缺失时用括号内默认值，并在输出中标注“假设”：

- 目标平台（默认：桌面三平台，不含移动端）。
- 现有代码与语言（默认：无既有代码，从零开始）。
- 分发方式（默认：安装包或单二进制，不依赖应用商店）。
- 性能上限（默认：启动 2 秒内、常驻内存 300 MB 内、安装包 100 MB 内）。
- 离线与合规（默认：允许联网，但密钥与用户数据不出本地）。
- 可访问性等级（默认：WCAG 2.2 AA 等价）。

## 桌面端

### 默认评估顺序

- **默认按 GPUI → Tauri → Electron 的顺序评估，但“评估顺序”不等于“默认选择顺序”。** 先验证排除条件，再进入下一候选；第一个通过全部门槛的候选才是选型结果。
- **GPUI 三道门槛不全，就不硬选，直接以 Tauri 为实际默认。** 门槛见下节；把三道门槛当成硬条件，而不是加分项。
- **Tauri 是多数业务桌面、已有 Web 前端代码、以及需要移动端时的实际默认。** 系统 WebView + 前端复用，包体与内存都在可接受区间；代价是引擎差异，见后文边界。
- **Electron 只在三种情况兜底：需要像素级一致、依赖最新 Chromium 能力、已有 Web 产品要快速套壳。** 其余场景先用 Tauri 评估，不要因为偏好直接上 Electron。

### 对比表

| 维度 | [GPUI](https://zed.dev/docs) | [Tauri](https://v2.tauri.app/) | [Electron](https://www.electronjs.org/docs/latest/) |
|---|---|---|---|
| 实现语言 | Rust，UI 也用 Rust | Web 前端 + Rust core | JS/TS + Node |
| 渲染 | 自绘 GPU（Metal/DX11/Vulkan） | 系统 WebView（WebView2/WKWebView/WebKitGTK） | 自带 Chromium |
| 平台 | 桌面三平台，无官方移动端 | 桌面 + iOS/Android | 桌面三平台，无移动 |
| 包体/内存 | 小、低 | 最小数百 KB，常见数 MB 到十几 MB，内存几十 MB | 百 MB 级包体，常驻数百 MB |
| 生态 | 只有核心原语，组件靠社区分叉 | 官方插件 + npm 前端生态 | npm 与成熟桌面应用生态可直接复用 |
| 可访问性 | AccessKit 接入较晚，仍在完善 | 继承 WebView，随引擎版本而异 | Chromium 级，语义树与读屏支持完整 |
| 安全 | 原生无 WebView 攻击面，依赖自担 | 进程隔离 + capability/权限 + CSP | 默认需大量加固（隔离、沙箱、CSP） |
| 许可 | Apache-2.0 | MIT/Apache-2.0 | MIT |
| 成熟度 | pre-1.0，破坏性变更，发版与生态分散 | 稳定版，有外部安全审计 | 长期维护，迭代历史最长 |
| 适用/不适用 | 数据密集、键盘驱动、行情/编辑器；不适合表单业务、要移动端、无 Rust 代码、强无障碍 | 多数业务桌面、可复用 Web 前端、要移动端；不适合像素级一致与重度自绘 | 已有 Web 产品、需最新 Chromium、要求绝对一致；不适合包体/内存敏感 |

### GPUI 的三道门槛

- **项目已有 Rust 代码与工具链。** 界面层也是 Rust，Web 前端代码不能直接复用；若项目没有 Rust 代码、或无法承担 Rust 工具链的构建与调试，直接跳过 GPUI。
- **产品是数据/键盘密集型专业工具。** 海量表格、编辑器、日志、行情这类场景，帧率与输入延迟就是产品卖点；普通表单业务用不到自绘带来的收益。
- **能锁版本并承担升级。** pre-1.0 意味着破坏性变更常态化，需要锁定 commit 或快照、自建 CI，并为每次升级补齐回归测试与迁移步骤。
- **GPUI 的现实必须写进选型记录：pre-1.0、破坏性变更、文档薄（主要靠读编辑器源码）、生态分散（社区分叉多个版本）、无官方移动端、无障碍仍在完善。** 因此它不适合被描述成"成熟通用首选"；不满足上述三条时，选择它是把框架风险转成产品风险。
- **同一套代码要上桌面 + Web + 移动，直接跳过 GPUI。** 它的强项在单平台性能，不在于跨端复用。

### Tauri 与 Electron 的边界

- **Tauri 的默认理由是复用前端与缩小包体，代价是"一次编写到处一致"并不成立。** WebView 引擎随系统与发行版变化，旧 Linux 的 WebKitGTK 可能缺特性或有 bug；关键界面要在三平台各跑一遍，别只在一台机器上验收。
- **需要三平台像素级一致，或依赖最新 Chromium API（新 CSS、WebGPU 等），选 Electron。** 系统 WebView 不可控，这类需求在 Tauri 上只能靠降级或放弃。
- **已有成熟 Web 产品、需要最低迁移成本套壳时，选 Electron。** 迁移成本最低，但要把安全加固清单当成交付条件：隔离、沙箱、CSP、外链与远程内容策略缺一不可。
- **Tauri 的工程成本在 IPC 边界与能力配置。** 前后端各写一层、权限按最小集声明；把它当成"更小的 Electron"会在第一次调试权限时返工。
- **包体或内存是硬指标（低端设备、内嵌分发）时排除 Electron。** 反过来，项目没有 Rust 代码、又无法维护 core 的构建链时，Tauri 的成本也会被低估。

### 其他桌面选项

- **[Flutter Desktop](https://docs.flutter.dev/)：已有 Flutter 移动端、要同一份 Dart 代码上桌面时选。** 自绘带来跨端一致，但原生观感与文本输入细节需要打磨。
- **[Qt 6](https://doc.qt.io/)：工业、嵌入式或需要长期稳定与成熟无障碍能力时选。** 注意 LGPL/GPL 与商业授权的区别，闭源分发要先算许可。
- **原生 [WinUI](https://learn.microsoft.com/windows/apps/winui/)/[SwiftUI](https://developer.apple.com/documentation/swiftui/)/[AppKit](https://developer.apple.com/documentation/appkit/)：单平台、要最佳系统集成与性能时选。** 代价是多平台就要多套代码与多套发布。
- **[Iced](https://iced.rs/)/[Slint](https://slint.dev/)/[egui](https://github.com/emilk/egui)：需要留在 Rust 生态但不愿承担 GPUI 风险时的退路。** 它们在稳定性与文档上更可预测，代价是组件丰富度不如 Web 生态。

## AI 与 Agent

### 默认：Eino

- **默认统一用 Eino。** [Eino](https://www.cloudwego.io/docs/eino/) 是 CloudWeGo 的 Go 语言 LLM 应用开发框架，覆盖模型接入、RAG 组件、工具调用、编排、Agent、人工介入与可观测性；绝大多数智能体需求不需要再引入第二套框架。源码与示例见 [GitHub](https://github.com/cloudwego/eino)。
- **组件先复用，再自研。** ChatModel、Retriever、Embedding、Indexer、ChatTemplate、Document Loader/Parser、Tools 都有现成抽象；新需求先看组件是否覆盖，不要先写一套平行实现。
- **用 ADK 构建 Agent。** Agent 抽象、ChatModelAgent、Runner、AgentEvent、ReAct、多 Agent 协作与中间件都在 ADK 里；不要把 Agent 循环散落在业务代码里。
- **用 Chain/Graph/Workflow 编排。** 线性流程用 Chain，有分支与并行用 Graph，需要人工节点与恢复用 Workflow；编排与组件分离，换模型或工具时不重写业务。
- **用 Interrupt/Checkpoint 做人工介入与恢复。** 需要审批、补充信息或长任务续跑时，把中断点与状态存下来；不要靠内存里的对话历史假装可恢复。
- **用 Callback/Trace 做可观测性。** 记录每次模型调用、工具调用、耗时与错误；trace 要能落到日志或链路系统，而不是只在控制台打印。
- **默认不引入第二套 Agent 框架。** 需要新能力时先看 Eino 的组件、ADK 与 Workflow 是否覆盖；同时维护两套编排与状态模型，会把调试和迁移成本翻倍。

### 适用边界

- **Eino 是 Go 框架。** 主产品不是 Go 时，把 Agent 层做成独立 Go 服务，通过 HTTP/gRPC 接入；不要让业务代码跨语言复制一套编排。
- **它不是模型托管服务。** 模型与密钥仍由你配置；BYOK、计费、配额与地区限制按供应商能力处理。
- **它不是零信任沙箱。** 工具执行、文件与 shell 权限仍要在外层隔离；框架不会替你做租户隔离。
- **它不是开箱即用的持久工作流引擎。** 长时任务要把 Checkpoint 与外部存储结合，明确重试、补偿与恢复边界；不要假设进程重启后状态还在。

### 安全与成本

- **工具权限默认最小。** 只暴露任务需要的工具；文件、shell、网络工具逐项确认，危险操作走人工审批。
- **提示注入仍然成立。** 仓库、网页、文档与工具返回都视为不可信输入；系统提示词不能替代权限与输出校验。
- **密钥走环境变量或密钥管理。** 不写进代码、配置与日志；BYOK 的请求路径与数据可见性要写清。
- **调用链要落库。** Callback/Trace 记录模型、工具、耗时与错误；实时事件不能当审计日志。
- **控制循环成本。** 工具数、重试与多 Agent 轮次都会放大 token；设调用上限、超时与终止条件。

## Web

- **默认按内容性质与现有代码分，不按偏好分。** 内容、营销、文档站 → [Astro](https://docs.astro.build/)；要 SSR + SEO 的 React 产品 → [Next.js](https://nextjs.org/docs)；已有 Vue 代码 → [Nuxt](https://nuxt.com/docs)；要小包体的全栈 → [SvelteKit](https://svelte.dev/docs/kit)；纯 SPA 或后台 → [Vite](https://vite.dev/guide/) + [React](https://react.dev/)。
- **登录态、服务端数据、SEO 三者同时成立，用全栈元框架。** 用 SPA 硬补服务端逻辑，最终会自己实现一套残缺的路由与缓存。
- **首屏内容为主、交互少，用 Astro 岛屿。** 长时交互界面（编辑器、仪表盘）用 SPA，SSR 收益很低。
- **先定部署目标，再核框架支持。** Node、边缘、纯静态三者的能力边界不同；把托管商特有语义写进业务代码，是最难偿还的退出成本。
- **例外：Vite 是构建工具，不含路由与 SSR。** Astro 不适合重交互；内容很少的小站上 Next.js 的 RSC 与缓存模型属于过度设计。设计层面的页面结构见 [模式-01 导航与信息架构](../02-patterns/01-navigation.md)。

## 移动端

- **默认：业务 App 且已有 React 代码 → [React Native](https://reactnative.dev/docs/getting-started) + [Expo](https://docs.expo.dev/)；要像素级自绘与跨端一致 → [Flutter](https://docs.flutter.dev/)；单平台或极致硬件性能 → 原生 [Kotlin](https://kotlinlang.org/docs/) / [Swift](https://www.swift.org/documentation/)；只共享业务逻辑、保留原生 UI → [KMP](https://kotlinlang.org/docs/multiplatform.html)。**
- **先确认是否必须上架。** 无法确认时默认 PWA 或 Web 容器优先；能覆盖的场景不必为"原生"付两套发布流程的代价。
- **要与平台控件完全一致，用 RN 或原生。** 要跨端像素一致，用 Flutter；两者不能同时最大化。
- **重相机、蓝牙、后台任务、传感器，用原生或写原生模块。** 在跨平台层硬绕硬件，会把平台升级变成持续返工。
- **默认优先跨平台。** 只有已存在两套原生工程与发布流水线，或平台深度能力是核心卖点时，才继续原生；不要为了统一技术栈牺牲平台能力。
- **例外：Flutter 包体较大、Dart 生态与非 Flutter 场景复用较窄；RN 的原生模块要跟 SDK 升级适配；原生的代价是两套代码、两套发布。** 交互与手势的跨端细节见 [模式-06 输入方式与手势](../02-patterns/06-input.md)。

## CLI

- **默认按运行时定：Rust → [clap](https://docs.rs/clap/latest/clap/)；Go → [Cobra](https://cobra.dev/)；Python → [Typer](https://typer.tiangolo.com/)（uvx/pipx 分发）；Node → [Commander](https://commander.js.org/)；Java → [picocli](https://picocli.info/)（可 native-image）。**
- **目标机有没有运行时，决定是否必须单二进制。** 这是 CLI 选型的第一约束，比库的 API 好坏更重要。
- **分发渠道定生态。** npm/pip 用户走 Node/Python，apt/brew/容器走 Go/Rust；渠道与语言错配会让安装体验变成文档负担。
- **子命令多、要插件机制，选有成熟命令树的库。** 高频被 shell 调用、冷启动敏感，选 Go/Rust 或 native-image。
- **需要交互界面时与 TUI 库同语言。** 少一次跨进程通信，就少一类版本与信号处理问题。
- **例外：库的选择不改变 CLI 契约。** stdout/stderr 分工、退出码、非 TTY 不阻塞这些要求照旧，见 [专业-01 命令行界面设计](../04-professional/01-cli.md)。

## TUI

- **默认按语言定：Rust → [Ratatui](https://ratatui.rs/)（即时模式，控件少、可控性高）；Go → [Bubble Tea](https://github.com/charmbracelet/bubbletea)（Elm 架构，配 Lip Gloss/Bubbles）；Python → [Textual](https://textual.textualize.io/)（组件化，终端、浏览器、SSH 皆可跑）；C/C++ → [notcurses](https://github.com/dankamongmen/notcurses)（真彩、多媒体）。**
- **只要进度条、表格或选择，用轻组件，别上全屏 TUI。** 全屏框架会带来焦点、重绘与终端兼容成本，一次性脚本不该承担。
- **跨 SSH、低带宽，坚持纯文本渲染。** 要图片或高帧率，才考虑 notcurses 或图形协议。
- **状态复杂、要单测，优先 Elm 架构。** Bubble Tea 与 Ratatui 的 TEA 模式天然可测；把状态散在渲染代码里，测试只能靠截屏。
- **单文件分发需求会反向决定语言。** 已有 Python 数据/运维代码时先用 Textual；要单二进制再迁 Rust/Go。
- **例外：焦点、颜色、Ctrl+C 的约束与选型无关，见 [专业-02 终端界面设计](../04-professional/02-tui.md)。** 选错框架可以换，交互契约不能破。

## 数据可视化

- **默认按定制度分：完全定制或非标准图形 → [D3](https://d3js.org/)；声明式 + 交互 + 数据变换 → [Vega-Lite](https://vega.github.io/vega-lite/)；探索性、最短代码 → [Observable Plot](https://observablehq.com/plot/)；大数据量、非常规图或跨框架复用 → [ECharts](https://echarts.apache.org/)；React 后台常规图（几千点以内）→ [Recharts](https://recharts.org/)。**
- **标准 mark 能表达就用 Vega-Lite/Plot，不能才动 D3。** D3 的 API 面积与概念负担较大，它的价值在底层控制，不在"更专业"。
- **点数过万或实时流，用 Canvas 渲染。** SVG 组件库在这个量级会先卡交互，再卡内存。
- **多框架复用图表，选 ECharts 或 Vega-Lite。** 绑定 React 组件的图表库，换框架时等于重写。
- **可访问性是硬要求时，优先 SVG 加语义描述。** ECharts 必须显式开启 aria 与 decal；颜色不能单独承载含义。
- **例外：常规图表优先 Recharts/Plot；只有标准 mark 无法表达时才用 D3。** 图表类型与诚实呈现的判断见 [数据-01 数据可视化](../03-data-and-ai/01-data-viz.md)，选型不能替代设计判断。

## 选型输出模板

| 字段 | 输出内容 |
|---|---|
| 输入 | 目标平台、现有代码与语言、分发方式、性能上限、离线与合规要求 |
| 候选与淘汰 | 每个候选被哪条约束淘汰；官方文档与实测结果各自说明了什么 |
| 代码复用 | 可复用的现有模块、需要重写的边界、工具链与构建产物体积 |
| 退出成本 | 数据与路由是否可迁移，绑定的是标准还是厂商 |
| 待验证风险 | 必须做 PoC 的点（性能、无障碍、引擎差异），以及验收标准 |

- **输出"为什么没选"，而不是只输出"选了什么"。** 淘汰理由要能被后续变更直接复用；只记结果，下一次选型会重复争论。

## 常见错误

- 没有 Rust 代码却按"默认顺序"直接上 GPUI，把框架风险变成产品风险。
- 把 GPUI 当成"成熟的 Electron 替代"，忽略 pre-1.0、文档薄与生态分散。
- 包体或内存是硬指标，却因为偏好而选 Electron。
- 需要三平台像素级一致，却选了系统 WebView 方案。
- 内部后台用 Next.js，没有 SEO/SSR 需求却白付 RSC 复杂度。
- 内容站用纯 CSR，首屏与核心 Web 指标一起崩。
- 把 Vite 当全栈框架，路由与 SSR 自己糊一套。
- 已经有 Eino 还引入第二套 Agent 框架，把编排与状态模型拆成两套。
- 把 agent 的实时事件直接当审计日志，没有落库也没有权限默认值。
- 要 100% 原生观感却选 Flutter；已有两套原生工程与发布流水线却硬上跨平台。
- Python CLI 要求毫秒级冷启动；一次性脚本上全屏 TUI 框架。
- 万级数据点用 SVG React 图表。

## 官方文档

- **桌面**：[GPUI](https://zed.dev/docs)、[Tauri](https://v2.tauri.app/)、[Electron](https://www.electronjs.org/docs/latest/)
- **AI / Agent**：[Eino](https://www.cloudwego.io/docs/eino/)、[Eino GitHub](https://github.com/cloudwego/eino)
- **Web**：[Next.js](https://nextjs.org/docs)、[Astro](https://docs.astro.build/)、[Nuxt](https://nuxt.com/docs)、[SvelteKit](https://svelte.dev/docs/kit)、[Vite](https://vite.dev/guide/)
- **移动端**：[Expo](https://docs.expo.dev/)、[React Native](https://reactnative.dev/docs/getting-started)、[Flutter](https://docs.flutter.dev/)、[KMP](https://kotlinlang.org/docs/multiplatform.html)
- **CLI**：[clap](https://docs.rs/clap/latest/clap/)、[Cobra](https://cobra.dev/)、[Typer](https://typer.tiangolo.com/)、[Commander](https://commander.js.org/)、[picocli](https://picocli.info/)
- **TUI**：[Ratatui](https://ratatui.rs/)、[Bubble Tea](https://github.com/charmbracelet/bubbletea)、[Textual](https://textual.textualize.io/)、[notcurses](https://github.com/dankamongmen/notcurses)
- **数据可视化**：[D3](https://d3js.org/)、[Vega-Lite](https://vega.github.io/vega-lite/)、[Observable Plot](https://observablehq.com/plot/)、[ECharts](https://echarts.apache.org/)、[Recharts](https://recharts.org/)

## 自检

- [ ] 选型从约束出发，能说清被淘汰的候选分别违反了哪条约束。
- [ ] 桌面端已按 GPUI → Tauri → Electron 评估，并写明 GPUI 三道门槛的逐条结论。
- [ ] 选 GPUI 时已记录 pre-1.0、升级与回归测试步骤、无障碍 PoC 结果；否则默认落在 Tauri。
- [ ] 选 Electron 时已列出像素一致或 Chromium 能力的具体依据，并附安全加固清单。
- [ ] 选 Tauri 时已在目标三平台验收过 WebView 差异，而不是只测一台机器。
- [ ] 使用 Eino 时，能说清 Agent/Graph/Workflow 的编排方式、Checkpoint 存储与工具权限边界。
- [ ] agent 的权限默认不是 allow，shell 执行在容器/VM 中隔离，密钥不在配置里。
- [ ] 事件与审计已落库，长时任务有超时与重试上限。
- [ ] Web/移动/CLI/TUI/图表各自写明了默认、决策规则与例外，没有只列名单。
- [ ] 输出模板已填满，且"为什么没选"可被后续会话直接复用，不需要重新推断。

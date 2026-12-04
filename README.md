# Universal Design Skill

> 平台无关、面向 AI agent 的产品设计规范库。A platform-neutral product design skill for AI agents.

**版本：1.0.1** · 2026-12-04

## 这是什么

Universal Design Skill 把 Apple 人机界面指南的通用设计判断蒸馏成一套可被 AI agent 直接读取的规范，并补充了 HIG 未覆盖的 CLI、TUI、专业软件/高密度工作流与技术栈参考。技术栈参考不单独成篇，附在各参考文档末尾。

它不是视觉模板，也不是某个框架的代码；它回答的是"在什么场景下、应该怎么判断、为什么"。

## 版本

- **1.0.1（2026-12-04）**：技术栈参考并入每篇参考文档末尾（共 20 篇），移除独立的技术栈文档。
- **1.0.0（2026-12-02）**：首次公开发布；21 篇参考文档，按 5 类组织。

## 目录结构

```text
universal-design/
├── SKILL.md
├── README.md
├── LICENSE
├── NOTICE.md
├── CHANGELOG.md
└── references/
    ├── 01-foundations/     # 基础 7 篇
    ├── 02-patterns/        # 模式 6 篇
    ├── 03-data-and-ai/     # 数据与 AI 3 篇
    ├── 04-professional/    # 专业形态 3 篇
    └── 05-tooling/         # 工具 1 篇
```

编号在类内从 01 开始，不再全局递增。技术栈参考不再单独成篇，附在各参考文档末尾。

## 安装

### 放入技能目录

```bash
git clone https://github.com/Quality-Project-Creator/universal-design-skill.git
```

把 `universal-design-skill` 文件夹复制到你的 Trae 技能目录，并命名为 `universal-design`，例如：

```text
.trae/skills/universal-design/
```

### 使用 zip

下载仓库 Release 中的 `universal-design-skill.zip`，解压到技能目录即可。

## 使用

让 AI 使用 `universal-design` 技能，例如：

- "用 universal-design 设计一个设置页。"
- "用 universal-design 评审这个界面的无障碍。"
- "用 universal-design 设计一个 CLI 工具。"
- "用 universal-design 帮我选桌面端技术栈。"

技能会先读 `SKILL.md`，再按任务路由只加载 1–3 篇相关文档。

## 文档索引

### 基础（01-foundations）

- [基础-01 设计原则与决策](references/01-foundations/01-principles.md)
- [基础-02 布局与自适配](references/01-foundations/02-layout.md)
- [基础-03 文字系统](references/01-foundations/03-typography-writing.md)
- [基础-04 颜色、深色模式与表面](references/01-foundations/04-color-materials.md)
- [基础-05 图标、图像与品牌](references/01-foundations/05-iconography-brand.md)
- [基础-06 无障碍与包容性](references/01-foundations/06-accessibility.md)
- [基础-07 动效、反馈与触感](references/01-foundations/07-motion-feedback.md)

### 模式（02-patterns）

- [模式-01 导航与信息架构](references/02-patterns/01-navigation.md)
- [模式-02 控件与输入框](references/02-patterns/02-controls.md)
- [模式-03 内容呈现与容器](references/02-patterns/03-content.md)
- [模式-04 浮层、菜单与系统消息](references/02-patterns/04-overlays.md)
- [模式-05 关键流程与状态](references/02-patterns/05-flows.md)
- [模式-06 输入方式与手势](references/02-patterns/06-input.md)

### 数据与 AI（03-data-and-ai）

- [数据-01 数据可视化](references/03-data-and-ai/01-data-viz.md)
- [数据-02 AI 产品与智能体接口](references/03-data-and-ai/02-ai-product.md)
- [数据-03 机器学习、增强现实与地图](references/03-data-and-ai/03-ml-ar.md)

### 专业形态（04-professional）

- [专业-01 命令行界面设计](references/04-professional/01-cli.md)
- [专业-02 终端界面设计](references/04-professional/02-tui.md)
- [专业-03 专业软件与高密度工作流](references/04-professional/03-pro-workflows.md)

### 工具（05-tooling）

- [工具-01 设计评审清单](references/05-tooling/01-review-checklist.md)

## 设计底线

1. 核心任务在最小窗口与最大字号下仍可完成。
2. 破坏性操作可撤销、可恢复或已确认。
3. 信息不只靠颜色传达，对比度达标。
4. 所有可点击目标热区 ≥44×44。
5. 核心任务可仅用键盘完成，焦点始终可见。
6. 每个可交互元素有可读名称，每张有意义的图片有替代文本。
7. 空、加载、错误、离线四种状态都有出口。
8. 返回或重进后，滚动位置、筛选与草稿不丢失。
9. 引导、权限、登录可跳过或延后。
10. 没有欺骗性文案、虚假紧迫感或诱导性默认值。

CLI、TUI 与专业软件按 专业-01/02/03 的硬约束执行：stdout/stderr 分工、退出码稳定、单一焦点、Ctrl+C/Z 不被劫持、批量可撤销。

## 来源与声明

- 主体由 Apple《人机界面指南》中文全集（174 篇）蒸馏而来；Apple HIG 内容的版权归 Apple Inc. 所有。
- 本项目不是 Apple 官方项目，与 Apple 无隶属、赞助或背书关系。
- CLI、TUI、专业软件与技术栈部分来自公开规范、框架官方文档与行业实践。
- 详细声明见 [NOTICE.md](NOTICE.md)。

## License

MIT；Apple HIG 原始材料的权利不在此许可范围内。详见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。

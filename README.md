<h1 align="center">Moment（此刻）</h1>

<p align="center">
  <strong>HarmonyOS 场景化信息与可交互动态桌面卡片应用 · 课表 / 待办 / 番茄钟多信号自动排优</strong>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HarmonyOS-API%2026%20%C2%B7%20Stage-111111?style=flat-square" alt="HarmonyOS API 26 Stage" />
  <img src="https://img.shields.io/badge/ArkTS-ArkUI%20%C2%B7%20Dynamic%20Form-2563EB?style=flat-square" alt="ArkTS ArkUI Dynamic Form" />
  <img src="https://img.shields.io/badge/Form%20Factor-Phone%20%C2%B7%202in1%20%E8%87%AA%E7%94%B1%E7%AA%97%E5%8F%A3-0EA5E9?style=flat-square" alt="Phone and 2in1" />
  <img src="https://img.shields.io/badge/Privacy-Local--First-059669?style=flat-square" alt="Local-First" />
</p>

<p align="center">
  <a href="#快速开始与权限说明"><strong>快速开始</strong></a> ·
  <a href="#桌面卡片预览">卡片预览</a> ·
  <a href="#这个应用能帮你搞定什么">核心功能</a> ·
  <a href="#多端适配与技术架构">技术架构</a> ·
  <a href="#项目结构">项目结构</a>
</p>

---

> 信息不必寻找，它会在合适的时候出现——把原本分散在课表、待办清单与番茄钟里的信息，按你当下所处的时间、地点和 Wi-Fi 自动排到桌面与眼前。

每天在教学楼、图书馆、会议室和通勤路上切换时，查看信息通常要重复一整套动作：

- 打开课表看下一节在哪、翻开待办确认哪个快截止、再切进计时器开启专注，同一个决策拆在三四个应用里来回点；
- 不同场景真正关心的内容完全不同（上课需要教室和节次，图书馆需要任务与番茄钟，通勤只需要接下来一小时预告），传统列表不会按当下环境重排优先级；
- 桌面小组件大多只是静态展示，点个“完成任务”或“开始专注”仍得把主应用完整拉起来；
- 使用个人课表、位置与 Wi-Fi 规则时，更希望所有记录都留在设备本地，而不是上传到第三方服务器。

**`Moment（此刻）`** 是一款基于 **HarmonyOS（API 26 · Stage 模型 · ArkTS / ArkUI）** 构建的场景化信息与桌面卡片应用：根据手动选择、地点 / Wi-Fi、当前课程与时间规则自动判定场景，通过 2×2 / 2×4 / 4×4 动态桌面卡片提供即点即用的交互，并完整适配手机与 2in1 自由窗口。

---

## 桌面卡片预览

| 2×2 | 2×4 | 4×4 |
| :---: | :---: | :---: |
| ![2×2 桌面卡片](exports/widgets/moment-scene-widget-2x2.png) | ![2×4 桌面卡片](exports/widgets/moment-scene-widget-2x4.png) | ![4×4 桌面卡片](exports/widgets/moment-scene-widget-4x4.png) |

---

## 这个应用能帮你搞定什么？

- **多信号场景推荐引擎**：内建图书馆、上课、会议、通勤等常用场景，严格按「手动选择 → 地点 / Wi-Fi → 课程 → 时间规则 → 默认场景」优先级完成决策。
- **当下优先级智能排序**：综合当前课程状态、任务截止时间、任务优先级与专注计时进度，把此刻最该处理的一条信息推到首屏焦点。
- **全来源课程管理**：支持手工增删改课程，并直接从系统日历选择导入或解析 VCS / ICS 课表文件。
- **场景化任务与番茄专注**：支持为不同场景配置带优先级与截止时间的任务，配合 `25` 分钟、`45` 分钟及自定义专注时长，随时开始或结束计时。
- **自动化场景切换规则**：按星期、时间段、地理位置或连接 Wi-Fi 自动触发场景切换，也可按需临时或持续锁定手动场景。
- **三尺寸可交互桌面卡片**：提供 `2×2`、`2×4`、`4×4` 三种 Dynamic Form 卡片规格，直接在桌面完成任务勾选、启停专注、恢复自动场景与切换场景。
- **完全本地优先**：所有课程、任务、规则、专注记录与偏好均存储在本机设备，不依赖远程账号。

---

## 多端适配与技术架构

### 技术栈

- **应用模型与语言**：HarmonyOS Stage 模型、ArkTS / ArkUI、HarmonyOS SDK API 26
- **卡片与持久化**：Dynamic Form 桌面卡片、ArkData Preferences 本地存储
- **测试体系**：Hypium / Hamock 单元测试

### 一多断点与 2in1（PC）自由窗口

- **一多响应式栅格**：遵循 `sm (< 600vp)` / `md (600–840vp)` / `lg (≥ 840vp)` 断点规范，基于 `GridRow / GridCol` 实现——首页在 `lg` 断点采用左场景英雄卡 + 右今日焦点双栏布局；课程 / 任务 / 规则列表在宽屏下采用双列卡片栅格（容器上限 `1040vp`）；表单与设置页保持居中窄栏阅读宽度。
- **2in1 自由窗口体验**：遵循华为《PC 窗口适配开发实践》声明 `2in1` 设备类型，通过 `ohos.ability.window.*` metadata 设定首次启动 `720×1080vp` 居中窗口（避免代码 `resize` 跳变）、开启 `setWindowRectAutoSave(true)` 窗口记忆、限制最小窗口 `360×240vp` 支持二分屏与最大化，并保留系统标题栏三键。

---

## 快速开始与权限说明

### 1. 环境与运行步骤

- **环境要求**：DevEco Studio（含 HarmonyOS SDK API 26）+ HarmonyOS 真机、模拟器或 Previewer。
- **构建运行**：

```bash
git clone https://github.com/peryixing-lab/Moment.git
```

1. 使用 DevEco Studio 打开仓库根目录，等待 `oh-package.json5` 依赖安装与工程同步完成；
2. 在 DevEco Studio 内为当前机器配置个人调试签名（证书、私钥与本机路径不提交到仓库）；
3. 选择 `entry` 模块与目标设备点击运行即可。

### 2. 权限按需申请说明

位置、Wi-Fi 与日历读取仅在开启对应场景或导入功能时触发，本地课程、任务、规则和专注记录均不会提交至仓库：

| 权限能力 | 触发场景与用途 |
| :--- | :--- |
| **日历读取** | 从系统日历选择并导入个人课程表 |
| **大致 / 精确位置** | 判断设备是否进入用户配置的地点规则范围 |
| **Wi-Fi 与网络信息** | 匹配用户设置的指定 Wi-Fi 场景规则 |
| **网络访问** | 满足 HarmonyOS 网络能力声明要求 |

<details>
<summary>展开查看：测试记录、视觉 QA 与安全规范</summary>

- **单元测试**：位于 `entry/src/test/`（基于 Hypium / Hamock）。
- **桌面卡片视觉验证**：已覆盖 `2×2`、`2×4`、`4×4` 三种卡片的最小、默认与最大 Previewer 尺寸，视觉与交互验收截图见 `qa/` 与 [`design-qa.md`](design-qa.md)。
- **签名与安全**：仓库通过 `.gitignore` 排除本机配置、构建产物、IDE 缓存、签名证书、私钥及环境文件，请在 DevEco Studio 中独立管理签名材料，勿将口令或证书提交到版本控制。

</details>

---

## 项目结构

```text
Moment/
├── AppScope/                         # 应用级配置与全局资源
├── entry/
│   └── src/main/
│       ├── ets/
│       │   ├── common/               # 颜色、排版、尺寸与通用工具
│       │   ├── components/           # ArkUI 通用组件
│       │   ├── database/             # 本地数据版本与迁移逻辑
│       │   ├── form/                 # 桌面卡片（Form）与数据适配
│       │   ├── model/                # 课程、任务、场景等数据模型
│       │   ├── pages/                # 首页与各管理页面
│       │   ├── repository/           # 本地数据访问层
│       │   └── service/              # 场景决策引擎、排序与业务服务
│       ├── resources/                # 字符串、颜色与卡片配置
│       └── test/                     # 单元测试用例
├── exports/widgets/                  # 桌面卡片展示图（2×2 / 2×4 / 4×4）
├── qa/                               # 视觉验收截图
└── design-qa.md                      # 桌面卡片视觉与交互 QA 记录
```

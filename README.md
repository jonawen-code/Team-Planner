# Team Planner

![Version](https://img.shields.io/badge/version-v2.0-blue) ![License](https://img.shields.io/badge/license-MIT-green)

Team Planner v2.0 是一个纯前端的团队年度 / 月度排期看板。v2.0 已从旧版单文件页面调整为 **HTML + JavaScript + CSS 模块化结构**，无需构建工具即可在浏览器中运行。项目排期及设置主要保存在浏览器本地，**GitHub 代码同步不等于业务数据同步或备份**。

## 功能特性

### 排期管理
- 年度总览 / 月度排期双视图切换
- 拖拽卡片调整日期、跨团队移动
- 在空白格拖选，快速新建排期
- Planned / Confirmed 两种状态
- 悬停查看负责人、地点、备注等详情
- **启动时自动定位到电脑当前年份和月份**

### 日历增强
- 中国法定节假日高亮（内置 2026 / 2027 数据）
- 调休工作日、周末标记
- 农历显示（月度视图，可开关）

### 展示与设置
- 列宽、字号、粗体、换行模式可调
- 按团队控制显示
- 简体中文 / 繁體中文 / English 三种语言
- 自定义标题、副标题和 Logo（URL 或本地上传）
- 系统设置包括基础配置、日历增强、职能团队、数据维护、版本更新等板块

### 数据管理
- 自动恢复缓存与轮转快照
- 回收站与撤销删除
- 导入校验、旧版数据兼容处理
- 数据备份提醒
- 导出 `.tplanner.json`；支持导入 `.json` / `.tplanner.json`

> **重要：** 浏览器本地数据不随 Git 提交或 GitHub 下载自动迁移。请定期使用应用的导出功能保存业务数据。不要向公开仓库提交内部排期或含敏感信息的 JSON 文件。

## 项目结构（v2.0）

```text
Team-Planner/
├── index.html   # 网页入口
├── app.js       # 应用逻辑、界面交互
├── data.js      # 数据与常量定义
├── style.css    # 页面样式
├── README.md    # 项目说明
├── LICENSE      # 许可证
└── .gitignore   # Git 忽略规则
```

四个程序文件 `index.html`、`app.js`、`data.js`、`style.css` **必须放在同一目录**。不能只下载 `index.html`，也不要随意更改脚本和样式文件的相对路径。

## 快速开始

### 直接使用
1. 下载仓库完整代码（例如 GitHub 的 **Code → Download ZIP**），解压后保持文件结构不变。
2. 用浏览器打开 `index.html`。
3. 使用工具，并定期导出项目数据备份。

### 使用 Git

```powershell
git clone https://github.com/jonawen-code/Team-Planner.git
cd Team-Planner
```

随后打开 `index.html`。本项目为纯前端应用，无需安装 Python、Streamlit 或运行构建命令。

## 版本说明

| 版本 | 说明 |
|---|---|
| **v2.0** | 模块化重构为 HTML、JS、CSS 多文件结构；后续更新实现启动时自动显示当前月份。 |
| v1.19 Build 01E | 旧版单文件阶段及数据恢复等功能演进。 |
| v1.2 | 早期多语言界面支持等更新。 |

**版本标识说明：** 上表是产品发布版本。旧数据的 schemaVersion、导出格式或恢复缓存格式标识可能继续使用历史版本号，以保持兼容；它们不应直接视为当前产品版本。

- 当前产品版本：**v2.0**
- 默认分支：`main`
- 最近一次已确认的代码提交（2026-12-05）：`7200dfa`，`Fix: automatically display current month on startup`
- 仓库：https://github.com/jonawen-code/Team-Planner

## 维护提示

- 修改前先备份重要业务数据。
- 代码改动先在本地测试，再提交和推送 GitHub。
- 不要将旧版单文件 `index.html` 直接覆盖 v2.0 的模块化入口。
- 若版本信息需要更新，请同步检查浏览器标题、系统设置、README 和项目说明文件；不要机械替换数据格式版本号。

## License

参见 [LICENSE](LICENSE)。

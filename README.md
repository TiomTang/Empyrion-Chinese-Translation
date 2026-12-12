# Empyrion 银河生存 汉化包

GitHub 发布：[TiomTang/Empyrion-Chinese-Translation](https://github.com/TiomTang/Empyrion-Chinese-Translation)（关注不迷路）

QQ 交流群：**455283526**（入群答案：CN9527）

---

## 📋 项目简介

本项目提供《Empyrion - Galactic Survival》（帝国霸业银河生存）的简体中文汉化，持续跟进游戏更新。

- **精校文本**：基本消除了网上流行版本中残留的颜色代码（`ffffff`）、错行等问题，并进行了小幅度的翻译修正。
- **持续维护**：随游戏版本更新同步跟进，不断补充完善。
- **Mod 支持**：覆盖主流 Mod（重铸伊甸园 1/2、AdA-2）。

> 原 RE1 语言文件有部分词条缺失——因为不知道原文内容，暂无法修正。有错漏的地方欢迎反馈。

---

## 📦 汉化覆盖

| 项目 | 版本 | 状态 |
|------|------|------|
| 游戏本体 | v1.20 | 持续跟进 |
| Mod：重铸伊甸园 1（RE1） | Build 86 | 仅维护修复，不再深度汉化 |
| Mod：重铸伊甸园 2（RE2） | Build 47 | 活跃跟进 |
| Mod：AdA-2 | 2.1.3.3 | 2026-12-12 更新 |
| Mod：Star Salvage Reborn | 7.26 Update| 2026-07-28 新增 |
| 教程：Guided Tutorial（新手指引） | 随游戏本体 v1.19 | 2026-08-07 新增 |
| 剧本：Default Multiplayer| 随游戏本体 v1.19 | 2026-08-27 新增 |

> **注意**：本体汉化必须安装；Mod 与教程汉化按需安装——玩哪个打哪个。

---

## 🚀 快速开始

### 下载

点击仓库右上角 **Code → Download ZIP**，解压后按下方对应平台操作。

### Steam

#### 本体汉化

1. 在 Steam 库中右键游戏 → **管理** → **浏览本地文件**
2. 进入类似 `C:\Steam\steamapps\common\Empyrion - Galactic Survival` 的目录
3. 将 `必需 - 本体汉化` 中的文件复制到该目录，覆盖原文件

#### Mod 汉化

将对应 Mod 汉化文件夹中的内容复制到 Mod 根目录（先要订阅Mod）：

| Mod | 路径 |
|-----|------|
| RE1 | `C:\Steam\steamapps\workshop\content\383120\2550354956` |
| RE2 | `C:\Steam\steamapps\workshop\content\383120\3143225812` |
| AdA-2 | `C:\Steam\steamapps\workshop\content\383120\3450067750` |
| Star Salvage Reborn | `C:\Steam\steamapps\workshop\content\383120\3409399573` |

### Epic

#### 本体汉化

将 `必需 - 本体汉化` 中的 `Content` 文件夹覆盖到游戏根目录的同名文件夹。

#### Mod 汉化

1. 将 Mod 放置到 `游戏根目录\Content\Scenarios\`（例如 RE2 解压后应位于 `Empyrion - Galactic Survival\Content\Scenarios\Reforged Eden 2`）
2. 将对应汉化文件夹中的所有内容拖入 Mod 目录，提示覆盖时确认

### 服务器

1. 用 `必需 - 本体汉化` 中的 `Content` 文件夹覆盖游戏根目录的 `Content`
2. 用剧本启动游戏后，进入对应 Mod 路径（如 `Content\Scenarios\Reforged Eden 2`），将汉化文件覆盖上去

### 教程汉化（Guided Tutorial）

新手指引场景汉化，Steam / Epic / 服务器安装方式相同：

1. 进入游戏目录 `Empyrion - Galactic Survival\Content\Scenarios\Guided Tutorial`
2. 将 `教程汉化 - Guided Tutorial` 文件夹中的内容（`Content`、`Extras`、`Playfields`）复制进去，提示覆盖时确认

---

## ⚠️ 已知问题

### PDA 文本旧存档不生效

PDA 汉化文本在旧存档中不加载。

**解决方案**：游戏中按 `~` 呼出控制台，输入 `pda readdata` 刷新 PDA 数据。⚠ 会重置任务进度，请酌情使用。

### 个别 NPC 对话框空白

表现为对话框无文字，非文本问题，应为游戏对中文的兼容性 bug。

**临时方案**：切换为英文 → 小退重进 → 完成对话 → 切回中文。

---

## ☕ 支持项目

如果觉得这个项目对你有帮助，欢迎请我喝杯咖啡 ☕

![赞赏码](assets/赞赏码.png)

### 感谢名单

youzi（贴吧）、杨文、史莱姆、Think and do、怀念小时候的空气、陈+、向阳、Z+、Nikita Buyanov、西春蘭、陈平安 等，以及部分匿名小伙伴 🙏

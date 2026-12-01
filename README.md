# persona-plugins —— 「伊蕾娜」的插件仓库

> **AI 制作的项目**：本项目由 AI 编程助手开发与维护。框架是框架、插件是插件，分开维护——这里是插件侧。

![Python](https://img.shields.io/badge/Python-3.8B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![OneBot](https://img.shields.io/badge/OneBot-12%20%7C%2011-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 这里放什么

随框架出厂的插件，按「她这个人」分类，每类一个 4 字模块：

| 目录 | 4 字模块 | 干什么 |
|---|---|---|
| `生活现场/` | 生活现场 | 日程 / 说说 / 生活节奏（日程即生活）|
| `情绪引擎/` | 情绪引擎 | 情绪变化、心情 |
| `记忆学习/` | 记忆学习 | 记忆卡 + 记忆账本 + 学习引擎 |
| `网络梗库/` | 网络梗库 | 搜索 + 梗词库 + 冲浪 + 说说 |
| `动作路线/` | 动作路线 | 路线记忆 + 动作权限 + 自定义动作 |
| `好友关系/` | 好友申请 | 好友/群请求处理 |
| `指令面板/` | 各指令 | 19 个主人指令 |
| `定时维护/` | 定时任务/夜间维护 | 后台定时维护 |
| `示范插件/` | 插件模板/插件开发.md | 开发模板 + 文档 |

## 怎么装

框架启动时从**插件根目录**加载。两种挂法：

1. **软链接**（推荐）：
   ```
   ln -s /path/to/persona-plugins /path/to/机器/核心/插件
   ```
2. **配置路径**：`参数配置.yaml` 设 `插件根目录: /path/to/persona-plugins`

## 写自己的插件

见 `示范插件/插件开发.md`。写完 `.py` 丢进外部插件目录 `~/.persona-plugins/` 即生效，
或放本仓库对应分类目录里随框架加载。也可以在**控制台 → 插件**页面导入（粘代码 / 粘 GitHub 链接）。

## 跟框架的关系

- 框架仓库：[persona-machine](https://github.com/ciaotanjiajun/persona-machine)
- 框架**零 import 插件**（走 `能力表`/`服务表`/`钩子`），插件坏了不拖垮框架
- 插件通过 `self.API`（API 门面）和 `取能力()` 用框架能力

## 免责声明

本仓库里的插件会模拟一个「会自己行动、会说话」的角色。她的回复由 LLM 生成，
不保证内容正确、不保证不冒犯。让她接管账号、自动发帖、自动加好友、自动付款前，
自己看过每个插件在干什么。

## License

MIT。插件里若有引用第三方代码，标注在文件头。

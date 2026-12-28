# BBC Learning English · 在线点读系统

[![Stars](https://img.shields.io/github/stars/ichochy/bbc.svg?style=social)](https://github.com/ichochy/bbc/stargazers)
[![License](https://img.shields.io/github/license/ichochy/bbc)](https://github.com/ichochy/bbc/blob/main/LICENSE)
[![Live](https://img.shields.io/badge/Live-在线体验-brightgreen)](https://bbc.ichochy.com)

**BBC Learning English** 在线听力播放器：课文朗读、单句点读、中英对照、多种循环模式，纯静态实现，浏览器打开即可使用。

![bbc](screenshot/bbc.webp)


在线体验：👉 **[https://bbc.ichochy.com](https://bbc.ichochy.com)**

---

## ✨ 功能特性

- 🎧 **音频播放**：播放 / 暂停、拖动进度条、当前时间与总时长显示
- 📍 **单句点读**：点击任意歌词句子即可从该句开始播放，同步高亮并自动滚动
- 🔁 **六种播放模式**
  | 模式 | 说明 |
  | --- | --- |
  | 默认模式 | 连续播放，不锁定句子 |
  | 点读模式 | 点击句子播放，播完该句后停在该句开头 |
  | 跟读模式 | 每句播完后暂停约 1.2 倍句长时间（按倍速折算），留出跟读间隙，再自动播放下一句 |
  | 单句循环 | 反复播放当前选中的句子 |
  | 本课循环 | 当前单元音频循环播放 |
  | 本书循环 | 当前单元播完后自动切换到下一课并继续播放 |
- 📖 **中英对照**：支持双语 / 仅英文 / 仅中文 / 模糊内容四种显示方式
- ⚡ **倍速播放**：0.5x、0.8x、1.0x、1.2x、1.5x、1.8x、2.0x
- 📚 **课本与课程管理**：从 `data.json` 读取课本目录，从各课本的 `book.json` 读取课程列表、封面与等级信息；支持 URL Hash（`#课本key`）切换课本
- 💾 **进度记忆**：自动保存已选课本、当前课程、播放进度、倍速、模式与主题到 `localStorage`
- 🚀 **预加载与缓存**：自动预加载下一课的 LRC 与音频，LRU 缓存避免重复请求
- 🌗 **深色 / 浅色主题**：默认跟随系统，可手动切换并记忆
- 📱 **响应式与 PWA**：适配手机、平板与桌面，提供 Web App Manifest 与图标
- ♿ **基础无障碍**：语义化按钮、ARIA 属性，菜单 / 歌词 / 课程列表支持键盘操作

---

## 📸 截图


![PC](screenshot/pc.webp)

![mobile](screenshot/mobile.webp)

---

## 🚀 快速开始

本项目无需构建与依赖安装，但使用 ES Module 与 `fetch`，需通过 HTTP(S) 访问（不能直接双击 `index.html` 用 `file://` 打开）。

```bash
# 在项目根目录启动任意静态服务器
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

部署到任意静态托管即可（GitHub Pages、Nginx、对象存储等）。自定义域名通过 `CNAME` 配置。

### 配置课本目录

根目录的 `data.json` 是全局课本目录：

```json
{
  "books": [
    {
      "key": "YL5A",
      "title": "BBC Learning English",
      "path": "https://example.com/books/BBC"
    }
  ]
}
```

- `key`：课本唯一标识，也用于 URL Hash（如 `#YL5A`）与本地进度存储
- `title`：课本显示名称
- `path`：资源目录地址（也可写作 `bookPath`），系统按 `${path}/book.json` 加载配置

未指定 Hash 时，按 `CONFIG.DEFAULT_BOOK_KEY`（默认 `YL5A`）回退，找不到则使用目录中第一个有效课本。

---

## 📦 外挂资源

播放器与学习资源完全解耦：一份学习资源就是一个可静态托管的目录，包含 `book.json`、每课的 MP3 音频与 LRC 歌词。

### 目录结构

```
your-book/
├── book.json          # 课本描述文件（必需）
├── cover.png          # 课本封面（可选）
├── unit1.mp3          # 课文音频
├── unit1.lrc          # 课文歌词（中英对照）
├── unit2.mp3
└── unit2.lrc
```

### book.json

```json
{
  "name": "BBC Learning English",
  "level": "BBC 英语学习",
  "cover": "cover.png",
  "units": [
    { "title": "Unit 1 46 Linden Street", "filename": "unit1" },
    { "title": "Unit 2 The Blind Date", "filename": "unit2" }
  ]
}
```

- `name` / `level`：显示在课本信息区的名称与说明
- `cover`：封面文件名（相对 `book.json` 所在目录，可选）
- `units[].filename`：必填，系统据此拼接 `${bookPath}/${filename}.mp3` 与 `${bookPath}/${filename}.lrc`
- `units[].title`：课程标题，缺省时自动生成为 `Unit N`

### LRC 歌词格式

每行格式为 `[mm:ss.xx]英文 | 中文`：

```lrc
[00:00.00]This is the first sentence. | 这是第一句。
[00:04.30]This is the second sentence. | 这是第二句。
```

- 时间戳支持 2 位或 3 位毫秒（如 `[00:04.30]`、`[00:04.300]`）
- 英文与中文用 `|` 分隔；中文可省略
- 解析时统一减去 `0.3s` 校准偏移（`CONFIG.PLAYER.TIME_OFFSET`），用于对齐音频
- 以 `#` 开头的行会被忽略；无效行会被跳过，结果按时间升序排列

---

## 🛠️ 技术实现

- **前端**：原生 HTML + CSS + JavaScript（ES Modules），无框架、无构建
- **音频**：封装 `HTMLAudioElement`，支持倍速、换源恢复时长、进度条指针拖动
- **数据加载**：`fetch` + `AbortController` 取消过期请求，避免快速切换课本 / 课程时竞态
- **缓存**：`CacheManager` 实现 LRU 缓存；`PrefetchService` 预加载下一课的 LRC 与音频
- **样式**：CSS 变量主题、响应式布局、外部字体（Google Fonts）

### 项目结构

```
.
├── index.html                  # 页面入口
├── css/
│   └── style.css               # 全局样式与主题变量
├── js/
│   ├── main.js                 # 应用入口，初始化各模块
│   ├── config.js               # 全局常量、默认配置与初始状态
│   ├── ReadingSystem.js        # 核心协调器：课本/课程/歌词/播放/偏好
│   ├── player/
│   │   └── AudioController.js  # 音频播放、进度条、倍速封装
│   ├── services/
│   │   ├── BookService.js      # 课本目录与 book.json 加载
│   │   └── PrefetchService.js  # 下一课歌词 / 音频预加载
│   ├── managers/
│   │   └── CacheManager.js     # 有容量上限的 LRU 缓存
│   ├── ui/
│   │   ├── LyricsView.js       # 歌词渲染、高亮、点读交互
│   │   ├── UnitView.js         # 课本/课程选择与课程列表
│   │   ├── OptionMenu.js       # 通用单选弹出菜单
│   │   ├── Toast.js            # 轻量提示
│   │   ├── theme.js            # 深浅主题管理
│   │   └── modal.js            # 打赏弹窗
│   └── utils/
│       ├── LRCParser.js        # LRC 解析与句子边界计算
│       ├── dom.js              # DOM 操作工具
│       ├── storage.js          # localStorage 封装
│       ├── helpers.js          # 通用工具函数
│       └── escape.js           # HTML 转义
├── data.json                   # 课本目录（需按实际资源地址配置）
├── manifest.webmanifest        # PWA 清单
├── screenshot/                 # 截图资源
└── CNAME                       # 自定义域名
```

> 说明：`REFACTORING.md` 为历史重构文档，部分文件划分与当前代码不完全一致，以本 README 和实际目录为准。

### 本地存储键

| 键 | 用途 |
| --- | --- |
| `selectedBookKey` | 上次选择的课本 key |
| `loopMode` | 播放模式 |
| `playbackRate` | 播放倍速 |
| `translationMode` | 翻译显示模式 |
| `theme` | 主题（`light` / `dark`） |
| `${bookKey}/currentUnitIndex` | 每本课本上次播放的课程索引 |
| `${bookKey}/${unitIndex}/playTime` | 每课的上次播放时间 |

---

## 🤝 如何贡献

欢迎一起完善这个项目：

1. 提交 Issue 反馈翻译错误、资源问题或功能建议
2. 提交 Pull Request 改进代码、修正字幕、添加新功能
3. 分享给更多英语学习者

---

## ☕ 支持与打赏

如果这个项目或内容曾对您有所帮助，欢迎给予一点支持：

- ⭐ **点一个 Star，鼓励项目持续维护**
- ☕ **请我喝杯咖啡或打赏一点生命值（可选）**

![Sponsor](https://image.ichochy.com/sponsor.jpg)

感谢每一位使用、关注、反馈和支持我的朋友。  
每一个 **Star** 和鼓励，都是我继续坚持下去的动力 ❤️

我是一个 80 后程序员，目前正在与白血病（CMML）抗争。  
继续维护项目、分享技术，希望这些内容能够持续帮助更多朋友。

感谢您的认可与善意，祝您一切顺利！

---

**Keep learning — progress comes with practice.**  
**坚持学习，每一天都有进步。**

---

## 推荐  
### AI 聚合平台
ZenMux：[API 聚合平台](https://mleo.site/api)  
支持 Claude、OpenAI、Grok、Gemini、DeepSeek 等……

### VPS
Lightnode：[1C2G-$7.71/Month](https://mleo.site/vps)  
泰国、印尼、新加坡、菲律宾、马来西亚、亚太等……

---

**作者**：iChochy  
**Blog**：https://ichochy.com  
**Email**：qim.dev@icloud.com  
**GitHub**：https://github.com/iChochy/BBC  

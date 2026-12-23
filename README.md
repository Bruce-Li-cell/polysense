# PolySense · 一词多义语境学习器

> 面向英语专业学生（专四 / 专八备考）的词汇学习 Web 应用。一个单词，不止一个意思——在真实语境中读懂它的每一面。

## 项目简介

英语中的高频词往往一词多义，单纯背诵中文释义容易混淆。PolySense 选取专四、专八常考的多义词，为每个词的不同义项分别配备地道例句、中文释义与易混辨析，帮助学习者在语境中建立「词义—语境」的直接联系，而非死记硬背。

## 功能介绍

- **多义词库**：内置 30 个专四专八高频多义词，共 77 个义项卡片，持续可扩展。
- **义项详解**：逐义项展示词性、英文释义、中文释义、真实例句、例句翻译与辨析提示。
- **快速检索**：支持按单词、中文释义或英文释义模糊搜索。
- **随机一词**：随机跳转单词，便于碎片化复习。
- **发音朗读**：调用浏览器语音合成朗读目标词。
- **学习进度**：自动记录已学单词，用浏览器本地存储持久化。
- **语境猜义自测**：给出例句，选择正确义项，8 题一组，即时反馈与计分。

## 技术栈

纯前端实现，无后端依赖：`HTML5` + `CSS3` + 原生 `JavaScript`。数据以 JS 对象内置于页面，学习进度使用 `localStorage` 存储。

## 运行说明

### 方式一：直接打开

双击 `index.html`，用任意现代浏览器（Chrome / Edge / Firefox）打开即可使用。

### 方式二：本地服务器（推荐）

```bash
# Python
python -m http.server 8000
# 或 Node.js
npx serve .
```

浏览器访问 `http://localhost:8000`。

### 部署到 GitHub Pages

1. 将本目录推送到 GitHub 仓库。
2. 进入仓库 Settings → Pages → Source 选择 `main` 分支 / root 目录。
3. 保存后即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。

## 在线演示

- GitHub Pages 网址：https://bruce-li-cell.github.io/polysense/
- GitHub 仓库：https://github.com/Bruce-Li-cell/polysense
- WorkBuddy 在线链接：https://polysense-learner.app.workbuddy.host/?sharecode=6VLJ5PHD7K

## 目录结构

```
polysense/
├── index.html   # 应用主体（结构 + 样式 + 逻辑 + 词库数据）
├── README.md    # 项目说明
└── LICENSE      # MIT 开源许可
```

## License

MIT © 2026


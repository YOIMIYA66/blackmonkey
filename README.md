<div align="center">

# 🐒 黑神话：悟空 — 仿官网静态网页设计

**纯 HTML5 + CSS3 + 原生 JavaScript 打造的沉浸式游戏官网静态展示页 ✨**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](styles.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](index.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-059669?style=flat-square)](#-快速预览)

<br />

<img src="images/trailer-thumb.png" alt="黑神话悟空主题视觉预览" width="82%" />

</div>

---

## ✨ 页面模块与视觉亮点

- 🎬 **全屏视频首屏（Hero Section）**：顶部固定导航搭配全屏循环背景视频（`video/video_WebTitle_batch.mp4`）与标语引导。
- 📰 **最新动态卡片区（News）**：三栏新闻卡片布局，展示更新日志、新角色预告与性能优化动态。
- 🎮 **游戏特色三栏画廊（Features）**：结合「关卡多端」「妖王凶猛」「变化无穷」三张实景视觉卡片呈现核心卖点。
- 🎥 **宣传片模态弹窗（Trailer Modal）**：点击播放按钮弹出模态播放器，支持关闭与背景点击自动暂停重置。

---

## 🖼️ 特色画廊预览

<table>
  <tr>
    <td align="center" width="33%">
      <img src="images/feature1.jpg" alt="关卡多端" width="100%" /><br />
      <strong>🏔️ 关卡多端</strong><br />
      <sub>体验全新的神话世界</sub>
    </td>
    <td align="center" width="33%">
      <img src="images/feature3.jpg" alt="妖王凶猛" width="100%" /><br />
      <strong>⚡ 妖王凶猛</strong><br />
      <sub>直面强敌，对阵昔日传奇</sub>
    </td>
    <td align="center" width="33%">
      <img src="images/feature2.jpg" alt="变化无穷" width="100%" /><br />
      <strong>🔥 变化无穷</strong><br />
      <sub>自由搭配法术，随心构筑天赋</sub>
    </td>
  </tr>
</table>

---

## 🚀 快速预览

零构建依赖，克隆后直接用浏览器打开或通过本地静态服务预览：

```bash
git clone https://github.com/YOIMIYA66/blackmonkey.git
cd blackmonkey

# 方式一：直接双击打开 index.html
# 方式二：使用 Python 启动本地静态服务
python -m http.server 8080
```

浏览器访问 `http://localhost:8080` 即可预览完整页面效果。

> 💡 注：仓库内置首屏背景循环视频 `video/video_WebTitle_batch.mp4`；模态弹窗内的完整宣传片文件因体积未随仓库提交，如需本地测试可自行放入 `video/` 目录。

---

## 📂 项目结构

```text
blackmonkey/
├── index.html                        # 页面结构与模态弹窗交互脚本
├── styles.css                        # 暗黑国风视觉样式与响应式布局
├── images/                           # 首屏宣传图与三栏特色视觉图
└── video/video_WebTitle_batch.mp4    # 首屏全屏背景循环视频
```

---

## ⚠️ 非商用致敬声明

本项目为个人前端学习与静态网页排版练习作品，灵感致敬 **《黑神话：悟空》（Black Myth: Wukong）**。页面中引用的美术图片与视频素材版权均归 **游戏科学（Game Science Interactive Technology Co., Ltd.）** 所有，**仅供学习交流，严禁任何商业用途**。

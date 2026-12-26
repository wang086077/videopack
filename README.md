<div align="center">

# 🎬 VidVault

**把任意文件无损藏进视频里，再原样取出来**

纯本地运行 · 零上传 · 单个 HTML 文件

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-browser-success)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local-brightgreen)

</div>

---

## ✨ 这是什么

VidVault 是一个在浏览器里运行的工具，可以把任意文件**嵌入到视频容器中**，视频照常播放，文件随时可以**完整提取**回来。所有处理都在本地完成，文件不会上传到任何服务器。

## 🚀 功能

| 功能 | 说明 |
| --- | --- |
| 📦 **嵌入** | 选择载体视频 + 要藏的文件，一键生成新视频 |
| 📂 **提取** | 从视频中还原出嵌入的文件，支持预览与下载 |
| 🔍 **结构检查** | 查看视频容器的盒（box）结构与嵌入数据分布 |
| 🔐 **AES-256-GCM 加密** | 可设密码加密嵌入内容，SHA-256 完整性校验 |
| 🎞️ **MP4 `uuid` 盒** | 利用 MP4 标准 `uuid` box 存储数据，不破坏视频结构 |

支持 MP4、MOV、WebM、MKV、AVI 等常见视频格式作为载体。

## 🖥️ 使用方法

**在线使用**（GitHub Pages 开启后）：

```
https://wang086077.github.io/videopack/
```

**本地使用**：下载 [`index.html`](index.html)，用浏览器打开即可，无需安装任何东西。

1. 打开页面，默认在「嵌入」标签
2. 拖入一个视频，再拖入要嵌入的文件
3. （可选）设置加密密码
4. 点击生成，下载得到的新视频
5. 需要取回时，切到「提取」标签，拖入该视频即可

## 🔒 隐私

- 所有读写、加密、校验都在浏览器本地完成
- 不联网上传文件（页面仅从 CDN 加载样式与图标库）
- 加密使用 Web Crypto API 的 AES-256-GCM

## ⚠️ 注意

- 部分平台会对上传的视频重新编码（转码），嵌入的数据可能因此丢失；请通过原文件方式传输
- 嵌入大文件会等比例增大视频体积
- 加密后请妥善保管密码，丢失无法恢复

## 📄 许可证

[MIT](LICENSE)

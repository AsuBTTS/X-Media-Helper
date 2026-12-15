# 𝕏-Media Helper

从 X 帖子下载原图、视频和动图，也能把分片拼回一张图，或把整图拆成几片。手机和电脑都能用，不用登录这个工具。

**[打开 𝕏-Media Helper](https://asubtts.github.io/X-Media-Helper/)** · [直接拆图](https://asubtts.github.io/X-Media-Helper/#split)

## 怎么用

| 你想做什么 | 操作 |
| --- | --- |
| 下载 X 帖子的素材 | 粘贴公开帖子链接，点「读取媒体」。单图默认保存原文件；视频可下载 X 提供的最高可用画质 MP4；X 动图可另存为 GIF。 |
| 拼回一张图 | 导入帖子里的分片，或拖入本地图片。拖动调整顺序，手机可点「上移」「下移」。如果是几张竖长条，选「横向」。 |
| 把整图拆成几片 | 打开「拆分图片」，选取整图，设置行列。要切成四张竖长条，就选 **1 行 × 4 列**。分片按顺序编号，可逐张下载或一次打包。 |

图片支持 PNG 和 JPEG，拼拆时不缩放。浅色和深色可以在页面右上角切换。仅支持公开 X 帖子，不支持私密帖子、直播或外部播放器。GIF 转换最长 20 秒，长边最多 480 像素。

## 技术栈

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Canvas API](https://img.shields.io/badge/Canvas_API-1D9BF0?style=flat-square)
![FxEmbed](https://img.shields.io/badge/FxEmbed-0F1419?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-24292F?style=flat-square&logo=github&logoColor=white)

本地图片和 GIF 转换都在浏览器内处理；公开帖子通过 FxEmbed 查询，文件从 X 的 CDN 获取。

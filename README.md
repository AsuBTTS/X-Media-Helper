# 𝕏-Media Helper

[中文](#中文) · [English](#english) · [打开网站 / Open the tool](https://asubtts.github.io/X-Media-Helper/)

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Canvas API](https://img.shields.io/badge/Canvas_API-1D9BF0?style=flat-square)
![FxEmbed](https://img.shields.io/badge/FxEmbed-0F1419?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-24292F?style=flat-square&logo=github&logoColor=white)

## 中文

从公开 X 帖子下载原图、视频和动图，也能把分片拼回原图，或把一张图拆成几片。手机和电脑都能用，无需注册。

**[打开工具](https://asubtts.github.io/X-Media-Helper/)** · [直接拆图](https://asubtts.github.io/X-Media-Helper/#split)

| 你想做什么 | 操作 |
| --- | --- |
| 下载 X 媒体 | 粘贴公开帖子链接，点「读取媒体」。单张图片默认保存原文件；X 动图点「下载 GIF」，普通视频点「下载 MP4」。 |
| 批量下载原图 | 导入多图后，点「批量下载原图（ZIP）」，每张图片单独保留原格式和画质。想拼成一张时，改点「下载合并图」。 |
| 拼回一张图 | 导入帖子的分片，或拖入本地图片。拖动调整顺序，手机可点「上移」「下移」。竖长条并排时，布局选「横向」。 |
| 拆分图片 | 点「拆分图片」，拖入本地图片，或粘贴图片直链或公开 X 帖子链接。有多张时先选一张。默认 **1 行 × 3 列**，最多 20 片。用行列输入框旁的 ▲ / ▼ 调数量，其他切法在下方。拖动预览里的分割线可以改变每片大小。分片依序编号，可逐张保存或打包。 |

拼图和拆图不缩放，支持导出 PNG 或 JPEG。选 JPEG 后可以用滑杆调整质量（75%–100%，默认 85%），并查看调整后的文件大小。主题默认跟随系统，界面语言默认跟随浏览器。可以在右上角手动切换中英文和浅深模式。仅支持公开 X 帖子，不支持私密帖、直播或外部播放器。GIF 转换最长 20 秒，长边最多 480 像素。

若图片站点不允许跨站读取，先保存图片再拖进来。

本地图片和 GIF 转换在浏览器里处理。公开帖子通过 FxEmbed 查询，媒体从 X 的 CDN 获取。

## English

Download original images, videos, and animated GIFs from public X posts. Stitch image strips back together or split an image into tiles. It works on desktop and mobile without an account.

**[Open the tool](https://asubtts.github.io/X-Media-Helper/)** · [Go straight to image splitting](https://asubtts.github.io/X-Media-Helper/#split)

| What you want to do | How |
| --- | --- |
| Download media from X | Paste a public post URL and click **读取媒体** (Load media). A single image downloads as the original file by default. Regular videos download as MP4. X animations download as GIF; the source MP4 is still available as a fallback. |
| Download original images in bulk | After importing multiple images, use **Download originals (ZIP)** to keep each image in its original format and quality. Use **Download stitched image** to combine them instead. |
| Stitch images | Import a post's images or drop in local files. Drag to reorder, or tap **上移** / **下移** (Move up / Move down) on mobile. Choose **横向** (Horizontal) to place vertical strips side by side. |
| Split an image | Open **拆分图片** (Split images). Drop in a local image, or paste a direct image URL or a public X post URL. If several images are available, pick one. The default is **1 row × 3 columns**, with up to 20 tiles total. Use ▲ / ▼ next to the row and column fields, or pick a preset below. Drag the cut lines to resize the tiles. Download the numbered tiles individually or as a ZIP. |

Stitching and splitting preserve pixel dimensions and support PNG and JPEG export. Choose JPEG to adjust quality (75%–100%, default 85%) and see the updated file size. The tool follows your system theme and browser language by default. The top-right controls let you switch between English and Chinese or change the theme. Private posts, live streams, and external players are unsupported. GIF conversion is limited to clips of up to 20 seconds and a maximum long edge of 480 pixels.

If a site blocks cross-origin access, save the image first and then drop it into the tool.

Local images and GIF conversion are handled in your browser. Public posts are looked up through FxEmbed, and media files come from X's CDN.

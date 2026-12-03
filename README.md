# christmas-tree-v17.6（Grand Luxury Tree v17.6.5）

单文件 Three.js 粒子聖诞树页面，带 MediaPipe 手势控制、照片、背景音乐、雪花与配色控制。已部署到 GitHub Pages。

## 在线访问

- https://qswqwq12gg.github.io/christmas-tree-v17.6/
- https://qswqwq12gg.github.io/

## 文件

- `index.html` — 完整单文件页面，67,684 字节，SHA256 `6574619c33f567976c83b734c6916a793ad4e55ead18900c4c21c4e6f542895d`

## 操作提示

- 空格：聚合（圣诞树） / Z：散开 / X：抓取照片
- 左上「场景定制」可改祝福语、字体、粒子与雪花参数
- 摄像手势与照片需要浏览器授权摄像头

## 来源与说明

页面取自上游公开仓库 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)，该仓库说明此文件由飞书 wiki 文档整理修复而来，版权归原作者。本仓库仅作个人收藏与演示部署。

## 外部依赖

- `three@0.160.0`（jsDelivr）
- `@mediapipe/tasks-vision@0.10.3`（jsDelivr）+ Google 手势模型
- Google Fonts（国内网络可能加载不到，字体会回退）
- 手势识别依赖 `storage.googleapis.com` 的手部模型，无摄像头或该域名不可达时仅影响手势功能，圣诞树本体正常。

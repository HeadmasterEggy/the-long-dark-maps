# The Long Dark Maps

> 🗺️ 交互式地图浏览工具，收录 [The Long Dark](https://www.intothelongdark.com/) 全区域高清地图。

## 预览

[在线浏览 →](https://headmastereggy.github.io/the-long-dark-maps)

## 功能

- **27 张区域地图** — 涵盖全游戏开放区域（Ash Canyon、Blackrock、Mystery Lake、Timberwolf Mountain 等）
- **交互式导航** — 快速切换区域、缩略图预览
- **标注与路径** — 重要地点、安全屋、连接通道一目了然
- **响应式设计** — 桌面端 / 移动端均可使用

## 技术栈

- 纯前端实现（HTML + CSS + JavaScript）
- 地图数据托管于 GitHub Pages
- 高清图源整理自 Into the Long Dark Wiki

## 文件结构

```
thelongdark_maps/
├── index.html          # 主入口
├── atlas.html          # 图集视图
├── view.html           # 单图查看
├── maps.js             # 地图加载逻辑
├── guides.js           # 标注数据
├── manifest.json       # 地图元数据
├── map_definitions/    # 27 张地图 JSON 配置
└── images/             # 高清地图图片
```

## 数据来源

- 地图原图：Into the Long Dark Wiki
- 整理 & 适配：Joey

---

*Made for survivors wandering the Quiet Apocalypse.*

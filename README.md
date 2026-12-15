<div align="center">

# jsyd-iptv

**江苏移动 IPTV 直播源**

OTT 魔百和信源 · 自用不定期更新 · 涵盖央视卫视、省内各市、NewTV 频道等

![License](https://img.shields.io/github/license/cicivi/jsyd-iptv?style=flat-square)
![Stars](https://img.shields.io/github/stars/cicivi/jsyd-iptv?style=flat-square&color=blue)
![Forks](https://img.shields.io/github/forks/cicivi/jsyd-iptv?style=flat-square&color=blueviolet)
![Commit activity](https://img.shields.io/github/commit-activity/m/cicivi/jsyd-iptv?style=flat-square&color=success)

</div>

> [!WARNING]
> **仅支持江苏移动宽带、移动蜂窝网络下使用。** 其它运营商网络下无法播放，并非源失效。

## 订阅地址

```text
https://raw.githubusercontent.com/cicivi/jsyd-iptv/refs/heads/main/m3u/iptv.m3u8
```

播放列表已内置节目单（`x-tvg-url`）与台标（`tvg-logo`）地址，支持节目单的播放器会自动匹配。

### 关于播放链接

信源来自**魔百和**平台，链接形如：

```text
http://ott.mobaibox.com/PLTV/3/224/322122****/index.m3u8
```

`ContentID`（`322122****`）是频道的唯一标识，前六位固定，**变更后四位即换台**。末尾的 `.m3u8` 是 HLS 索引文件，播放器据此拉取分片。

江苏移动另有银河（GITV）平台信源，域名与 ID 体系均不同，两者无法互相套用，本项目未收录。

## 频道一览

共 **210** 个频道、**12** 个分组。

| 分组 | &nbsp;&nbsp;数&nbsp;量&nbsp;&nbsp; | 说明 |
| :--- | :---: | :--- |
| 央视频道 | 29 | 央视全套，含风云系列、央视台球等付费频道 |
| 卫视频道 | 43 | 全国各省市卫视，含凤凰卫视三套，以及第一财经、金鹰卡通、卡酷少儿等专业频道 |
| 江苏省内 | 58 | 省级频道与 13 市地方台，覆盖南京、苏州、无锡、徐州等市及下辖县市 |
| 4K8K频道 | 18 | 央视 4K/8K、咪咕 4K 及各省卫视 4K 版本 |
| NewTV频道 | 22 | 剧场、电影、军事、综艺等轮播频道 |
| 广播Radio | 9 | 江苏本地广播电台 |
| 体育频道 | 7 | 睛彩系列、咪咕体育等 |
| iHOT频道 | 7 | 环球电视网、CETV、AI 直播等 |
| 动画频道 | 6 | 少儿向动画轮播 |
| 影视频道 | 4 | 黑莓电影、高分电影等 |
| 音乐频道 | 4 | 咪咕音乐、QQ 音乐台等 |
| 街景直播 | 3 | 南京长江大桥、南京南站、新街口 |

4K8K 分组中的 CCTV 1 / 3 / 5 / 16 为 4K 版本，与「央视频道」中的同名普通版本并存，并非重复条目。

## 效果展示

<div align="center">
  <img src="docs/示例.jpg" alt="播放效果示例" width="100%">
</div>

---

## 衍生产物

以下内容与直播源本体相互独立，更新节奏不同步。

### TVbox 多仓

聚合了 10+ 个第三方单仓接口，方便在软件内直接切换。

```text
https://raw.githubusercontent.com/cicivi/jsyd-iptv/refs/heads/main/m3u/tvbox.json
```

### 影视仓教程

面向新手的图文教程，从寻找影片到解决卡顿。

在线地址：https://cicivi.github.io/jsyd-iptv/ysc-guide.html

### 背景墙纸

两张 1920×1080 墙纸，可用作 APP 界面背景。

| 墙纸一 | 墙纸二 |
| :---: | :---: |
| <img src="wall.png" alt="背景墙纸一" width="100%"> | <img src="slim.png" alt="背景墙纸二" width="100%"> |
| [wall.png](https://raw.githubusercontent.com/cicivi/jsyd-iptv/refs/heads/main/wall.png) | [slim.png](https://raw.githubusercontent.com/cicivi/jsyd-iptv/refs/heads/main/slim.png) |

---

## 致谢

- 节目单：[老张的EPG](https://epg.51zmt.top:8001/)
- 台标：[@taksssss](https://github.com/taksssss/tv)、[@vircloud](https://github.com/vircloud/TVLogo)、[@dxdragon](https://github.com/dxdragon/myTV)
- 编撰参考：[@fanmingming](https://github.com/fanmingming/live)，对大佬表示膜拜
- 频道整理：恩山论坛各位大佬

感谢以上各位的辛苦付出与帮助。如本项目有任何不当之处，欢迎批评指正。

## 说明

本项目只收录频道名称与播放地址，不存储、不转码、不分发任何音视频内容，所有直播流均来自公开可访问的 OTT 源；频道名称与台标版权归各自权利人所有，侵删。仅供个人学习与技术交流，使用者需自行遵守所在地法律法规。

<div align="center">
  <sub>GPL-2.0 · 如果这个项目对你有帮助，欢迎点个 Star</sub>
</div>

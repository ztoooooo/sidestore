# Tony 的 SideStore 源

每日自动同步的 SideStore / AltStore 软件源：聚合 Camlo（开幕）、Erosion-CN、GuoDuo 等来源，每个应用只保留最新版本，GitHub 下载链接经 ghfast.top 国内加速。

## 在 SideStore 里添加

任选一个地址粘贴到 SideStore → Sources → + ：

- 加速版（推荐）：`https://ghfast.top/https://raw.githubusercontent.com/ztoooooo/sidestore/main/source.json`
- jsDelivr CDN：`https://cdn.jsdelivr.net/gh/ztoooooo/sidestore@main/source.json`
- GitHub 原始：`https://raw.githubusercontent.com/ztoooooo/sidestore/main/source.json`

## 来源

| 来源 | 类型 | 地址 |
| --- | --- | --- |
| Camlo（开幕） | GitHub 仓库自带源 | https://github.com/Kianuni/Camlo （repo_cn.json） |
| Erosion-CN | GitHub 仓库自带源 | https://github.com/Kianuni/Erosion-CN （apps.json） |
| GuoDuo 官方源 | 第三方源（扁平格式，已转换） | https://dl.oneduo.app/guoduo/guoduo.json |
| HGhubX | GitHub Releases（取最新正式版的 iOS IPA） | https://github.com/zxsos/HGhubX |
| RubyReel | GitHub Releases（取最新正式版的 iOS IPA） | https://github.com/mengangs/RubyReel |
| Coda | GitHub Releases（取最新正式版的 iOS IPA） | https://github.com/Wow-CaiCai/Coda |
| Regram | 第三方源（只收录 Duplicate 版） | https://altstore.fouadraheb.com |

## 维护方式

由 Pax 每日约 09:00（Asia/Shanghai）自动检查各来源更新：有新版本时重新生成 `source.json` 并提交到本仓库；无更新则不提交。本文件与 `source.json` 均由自动同步维护，请勿手动编辑 `source.json`。

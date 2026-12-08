# 快应用 → 安卓 APK：沙耶之歌 / 千恋万花

这两个包原本是「快应用」格式（`manifest.json` + `pages/`，给手表做的），在安卓手机上没法直接安装。
这里把包里的剧本和图片抽出来，重做成独立 APK：WebView 外壳 + 自写的视觉小说引擎，离线运行、无广告、无网络权限。

## 下载

| 作品 | 文件 | 版本 | 包名 | 大小 |
| --- | --- | --- | --- | --- |
| 沙耶之歌 | [Saya-no-Uta-1.2.0.apk](https://github.com/differentiatej-coder/galgame-apk/releases/download/v1.0.0/Saya-no-Uta-1.2.0.apk) | 1.2.0 | `com.saya.nouta` | 6.4 MB |
| 千恋万花 | [Senren-Banka-1.2.6.apk](https://github.com/differentiatej-coder/galgame-apk/releases/download/v1.0.0/Senren-Banka-1.2.6.apk) | 1.2.6 | `com.senren.banka` | 5.6 MB |

也可以直接进 [Releases](https://github.com/differentiatej-coder/galgame-apk/releases/tag/v1.0.0) 页面点下载。

SHA-256：

```
308ea5c4311515035303e45b605b13124ac2b5699a15d90eaa5d36924b0f5a89  Saya-no-Uta-1.2.0.apk
cbac7f40a3e9af2f6dc8e7381061403a97ade230b3f4a8b9555c0ad66ece0579  Senren-Banka-1.2.6.apk
```

## 内容

- **沙耶之歌**：44 章、约 3400 句台词、3 个结局（终幕 / 坏结局 / 狂乱结局），260 张 CG、90 张立绘。
- **千恋万花**（ATRI 引擎改编版）：6 章、约 1085 句台词，包含 b101–b105 与「结语」，收录至「敬请期待」。

## 安装

1. 下载对应 apk；
2. 点开安装，首次需要允许「安装未知来源应用」；
3. Android 5.0 以上；不需要联网。沙耶之歌不申请任何权限，千恋万花只申请振动。

## 功能

- 点击推进、打字机文本、分支选项、章节跳转
- 自动存档 + 6 个手动存档位、章节选择
- 文字速度 / 字号 / 文字颜色、背景「适应 / 填充」、振动开关、自动播放
- 右滑呼出菜单；返回键 = 关面板 / 开菜单 / 退出
- 存档优先走 App 的 SharedPreferences，避开 WebView 在 `file://` 下 localStorage 不可用导致丢档的问题

## 说明

- 两个作品都是非商业的粉丝移植：沙耶之歌移植 `@liuyuze61`；千恋万花源码 `@liuyuze61`、改编 `@ppyycc`、剧本 `@假鲜葱`、UI `@无源流沙`。
- 原作版权归 Nitroplus「沙耶の唄」/ ゆずソフト「千恋＊万花」所有。
- 本仓库只做格式转换，供个人保存与学习，请勿商业使用或大范围传播，下载后 24 小时内删除。
- 内容包含血腥、暴力及成人向描写，请自行判断是否适合游玩。

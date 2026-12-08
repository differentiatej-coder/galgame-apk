# 快应用 → 安卓 APK：沙耶之歌 / 千恋万花

> **仅供学习交流使用。** 请于下载后 24 小时内删除，禁止商用、禁止二次传播。
> 剧本、美术等版权归原作者与移植作者所有，本仓库只做格式转换（快应用 → Android WebView）。

这两个包原本是「快应用」格式（`manifest.json` + `pages/`，给手表做的），在安卓手机上没法直接安装。
这里把包里的剧本和图片抽出来，重做成独立 APK：WebView 外壳 + 自写的视觉小说引擎，离线运行、无广告、无网络权限。

## 原作者与移植作者

| 作品 | 原作 | 快应用移植 / 改编 |
| --- | --- | --- |
| **沙耶之歌** | Nitroplus「沙耶の唄」 | 快应用移植：[@liuyuze61](https://github.com/liuyuze61) |
| **千恋万花** | ゆずソフト「千恋＊万花」 | 引擎源码：[@liuyuze61](https://github.com/liuyuze61)<br>改编：[@ppyycc](https://github.com/ppyycc)<br>剧本：@假鲜葱<br>UI：@无源流沙 |

感谢以上作者。本仓库的 APK 是在他们作品基础上做的格式转换，剧本与图片资源未作修改（仅清理了原生引擎的音效标记）。

## 下载

| 作品 | 文件 | 版本 | 包名 | 大小 |
| --- | --- | --- | --- | --- |
| 沙耶之歌 | [Saya-no-Uta-1.2.0.apk](https://github.com/differentiatej-coder/galgame-apk/releases/download/v1.0.0/Saya-no-Uta-1.2.0.apk) | 1.2.0 | `com.saya.nouta` | 6.4 MB |
| 千恋万花 | [Senren-Banka-1.2.6.apk](https://github.com/differentiatej-coder/galgame-apk/releases/download/v1.0.0/Senren-Banka-1.2.6.apk) | 1.2.6 | `com.senren.banka` | 5.6 MB |

也可以进 [Releases](https://github.com/differentiatej-coder/galgame-apk/releases/tag/v1.0.0) 页面点下载。

SHA-256：

```
5f797694ab5eb0fd4b6e0b78345439e23c50c0efb037b50c9e1178a7045eed82  Saya-no-Uta-1.2.0.apk
745b309c08f785896666ce071c809d7adcf85a83b03216d7e1346f579bb79e4b  Senren-Banka-1.2.6.apk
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
- 标题页与「关于」页均标注原作者、移植作者及「仅供学习交流」声明
- 存档优先走 App 的 SharedPreferences，避开 WebView 在 `file://` 下 localStorage 不可用导致丢档的问题

## 免责声明

1. 本仓库内容仅供**学习交流**使用，请勿用于任何商业用途。
2. 请于下载后 **24 小时内删除**，请勿在公开平台转载、传播。
3. 所有剧本、图片、音乐等素材版权归原作者（Nitroplus / ゆずソフト）及移植作者（@liuyuze61、@ppyycc、@假鲜葱、@无源流沙）所有。
4. 内容包含血腥、暴力及成人向描写，请自行判断是否适合；因使用本仓库内容产生的一切后果由使用者自负。
5. 如有侵权，请联系删除。

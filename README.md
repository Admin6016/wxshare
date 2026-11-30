<div align="center">

# wxshare

### 把微信聊天记录，一键分享到任何 App

长按消息 → 转发 → **通用分享**，iOS 系统分享面板直接弹出来。备忘录、邮件、文件、AirDrop、Notion、Telegram、你自己的 App，想去哪去哪。

![微信 8.0.75](https://img.shields.io/badge/WeChat-8.0.75-07C160?style=flat-square)
![iOS 17](https://img.shields.io/badge/iOS-17.0-000000?style=flat-square&logo=apple)
![arm64](https://img.shields.io/badge/arch-arm64-555?style=flat-square)
![version](https://img.shields.io/badge/version-0.0.1-2F80ED?style=flat-square)

</div>

<p align="center">
  <img src="docs/forward-panel.jpg" width="30%" alt="转发到其他应用：通用分享">
  <img src="docs/settings-menu.jpg" width="30%" alt="外部分享菜单开关">
  <img src="docs/settings-entry.jpg" width="30%" alt="设置入口">
</p>

**版本** 0.0.1

**GitHub 主页** [github.com/Admin6016](https://github.com/Admin6016)

---

## 为什么需要它

微信的「转发到其他应用」只能发给企业微信，剩下的路只有截图、拼长图、或者干脆手抄。

wxshare 在这块面板里加了一项 **通用分享**：点它，iOS 原生分享面板接管，聊天内容按类型整理好送出去，中间不再经过任何第三方服务器。

## 一条消息，六种都能走

| 你转发的 | 对方收到的 |
| --- | --- |
| 💬 文字消息 | 带发送者的成段文本，多条一起转也不乱 |
| 🖼 图片 | 原图文件，不压缩 |
| 📎 文件 | 文件本体，名字和类型都在 |
| 🎬 视频 | 视频 + 封面 |
| 🗂 聊天记录（合并转发） | 展开成可读的完整文本 |
| 🃏 视频号卡片 / 转账等 | 转成文字摘要，不会丢信息 |

## 三步开始

**1.** 到 [Releases](../../releases) 下载 `Wxshare.dylib`

**2.** 用 TrollFools 把它注入微信（或者用自己的证书重签名后注入）

**3.** 重启微信，`我 ▸ 设置 ▸ 外部分享菜单` 打开开关，然后去长按任意消息试试

```
长按消息 → 转发 → 转发到其他应用 → 通用分享 → 选 App → 完成
```

## 一些细节

- 开关随时可关，关掉后面板恢复原样，不留痕迹
- 导出走 iOS 系统分享面板，插件本身不联网、不上传、不保存你的聊天内容
- 设置页里有「关于」一栏，可以直达作者
- 深色、浅色模式都按微信原生样式适配

## 常见问题

**升级微信后不见了？**
微信每次升级会重写 App 本体，重新注入一次 `Wxshare.dylib` 即可。升级前建议先移除插件。

**会不会封号？**
插件只做 UI 层的转发面板扩展，不读取数据库、不改通讯协议、不发任何请求。但第三方插件始终有风险，介意的话请勿使用。

**支持哪些版本？**
当前适配微信 8.0.75 / arm64 / iOS 17.0。其他版本没有测试，遇到问题欢迎在 Issues 里说明版本号。

## 免责

仅供备份**自己**的聊天记录使用。请遵守当地法律与微信用户协议，作者不对使用后果与账号风险负责。

<div align="center">

**觉得好用就点个 ⭐**

</div>

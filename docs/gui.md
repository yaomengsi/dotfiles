# GUI 软件四个平台对比

图例：✅ 有官方原生版｜🔄 用替代方案｜🌐 只能用网页版｜⚠️ 有但需要注意

Windows 那一列就是你现在装着的版本，所以全是 ✅。

## 开发工具

| 软件                          | Windows | macOS |        Fedora        |        Ubuntu        |
| ----------------------------- | :-----: | :---: | :------------------: | :------------------: |
| Zed                           |    ✅    |   ✅   |          ✅           |          ✅           |
| VS Code                       |    ✅    |   ✅   |          ✅           |          ✅           |
| Warp                          |    ✅    |   ✅   |          ✅           |          ✅           |
| Alacritty                     |    ✅    |   ✅   |          ✅           |          ✅           |
| Neovide                       |    ✅    |   ✅   |          ✅           |          ✅           |
| Postman                       |    ✅    |   ✅   |          ✅           |          ✅           |
| DBeaver                       |    ✅    |   ✅   |          ✅           |          ✅           |
| MongoDB Compass               |    ✅    |   ✅   |          ✅           |          ✅           |
| Another Redis Desktop Manager |    ✅    |   ✅   |          ✅           |          ✅           |
| NoSQLBooster                  |    ✅    |   ✅   |          ✅           |          ✅           |
| CC Switch                     |    ✅    |   ✅   |          ✅           |          ✅           |
| Cursor                        |    ✅    |   ✅   |          ✅           |          ✅           |
| Orca                          |    ✅    |   ✅   |          ✅           |          ✅           |
| Paseo                         |    ✅    |   ✅   |          ✅           |          ✅           |
| DeepSeek Harness              |    ✅    |   ✅   |   🔄 `npx` 网页界面   |   🔄 `npx` 网页界面   |
| WorkBuddy                     |    ✅    |   ✅   | 🔄 CodeBuddy 命令行版 | 🔄 CodeBuddy 命令行版 |

## AI 客户端

| 软件    | Windows | macOS |   Fedora   |   Ubuntu   |
| ------- | :-----: | :---: | :--------: | :--------: |
| Claude  |    ✅    |   ✅   | 🌐 + 命令行 | 🌐 + 命令行 |
| ChatGPT |    ✅    |   ✅   |     🌐      |     🌐      |
| Codex   |    ✅    |   ✅   | 🌐 + 命令行 | 🌐 + 命令行 |
| 豆包    |    ✅    |   ✅   |     🌐      |     🌐      |
| 元宝    |    ✅    |   ✅   |     🌐      |     🌐      |
| 千问    |    ✅    |   ✅   |     🌐      |     🌐      |

## 聊天和办公

| 软件       | Windows | macOS |     Fedora      |     Ubuntu      |
| ---------- | :-----: | :---: | :-------------: | :-------------: |
| 微信       |    ✅    |   ✅   |        ✅        |        ✅        |
| 飞书       |    ✅    |   ✅   |        ✅        |        ✅        |
| Telegram   |    ✅    |   ✅   |        ✅        |        ✅        |
| Discord    |    ✅    |   ✅   |        ✅        |        ✅        |
| ToDesk     |    ✅    |   ✅   |        ✅        |        ✅        |
| WPS Office |    ✅    |   ✅   |        ✅        |        ✅        |
| 微信输入法 |    ✅    |   ✅   | 🔄 fcitx5 + rime | 🔄 fcitx5 + rime |

## 代理

| 软件            | Windows | macOS | Fedora | Ubuntu |
| --------------- | :-----: | :---: | :----: | :----: |
| Clash Verge Rev |    ✅    |   ✅   |   ✅    |   ✅    |
| Clash Party     |    ✅    |   ✅   |   ✅    |   ✅    |

## 金融

| 软件     | Windows | macOS |                  Fedora                   | Ubuntu |
| -------- | :-----: | :---: | :---------------------------------------: | :----: |
| Binance  |    ✅    |   ✅   |                     ✅                     |   ✅    |
| 富途牛牛 |    ✅    |   ✅   | ⚠️ 官方只写了支持 Ubuntu，下载页没看到 rpm |   ✅    |
| OKX      |    ✅    |   ✅   |                     🌐                     |   🌐    |
| 金十数据 |    ✅    |   ✅   |                     🌐                     |   🌐    |

## 其他

| 软件     | Windows | macOS | Fedora | Ubuntu |
| -------- | :-----: | :---: | :----: | :----: |
| Deskflow |    ✅    |   ✅   |   ✅    |   ✅    |
| Readest  |    ✅    |   ✅   |   ✅    |   ✅    |

---

## 汇总（共 37 个）

|        | Windows | macOS |  Fedora  | Ubuntu |
| ------ | :-----: | :---: | :------: | :----: |
| ✅ 原生 |   37    |  37   | 25 + 1 ⚠️ |   26   |
| 🔄 替代 |    0    |   0   |    3     |   3    |
| 🌐 网页 |    0    |   0   |    8     |   8    |

## 结论

- **macOS**：能完全替代 Windows，37 个软件都有原生版，AI 客户端和国内软件体验最好。
- **Ubuntu 和 Fedora**：结果几乎一样，只差在富途牛牛。官方只写了支持 Ubuntu，大部分国内软件也是优先出 deb 包。
- **Linux 共同的短板**：AI 桌面客户端（6 个都只能用网页版或命令行）、OKX、金十数据、WorkBuddy、DeepSeek Harness 都没有原生 Linux 版。
- **选哪个 Linux**：Fedora 的软件更新、Wayland 和 KDE 体验更好。Ubuntu 对国内软件兼容性略好，富途牛牛可以直接装。如果坚持用 Fedora，富途牛牛可以用 Distrobox 开一个 Ubuntu 容器来跑。

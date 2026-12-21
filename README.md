# Tihu-Switch 官方下载

**[Tihu-Switch 1.4.0](https://github.com/DuouTech/tihu-switch-releases/releases/tag/v1.4.0)** · Windows x64 · 当前用户安装

[国内下载（CNB）](https://cnb.cool/duoutech/tihu-switch/-/releases/latest/download/Tihu-Switch_x64-setup.exe) · [GitHub 下载](https://github.com/DuouTech/tihu-switch-releases/releases/latest/download/Tihu-Switch_x64-setup.exe) · [历史版本](https://github.com/DuouTech/tihu-switch-releases/releases)

修复了部分 Codex 长会话无法继续和断线后请求可能重复发送的问题。Codex、Grok Build 可通过路由使用 Gemini 原生接口。用量详情显示推理强度和计价依据，支持 DeepSeek 峰谷估算。

## 升级

- 已安装的用户可以从「设置 → 关于」检查更新。手动升级前请退出本地路由，保持原安装目录，保留 `.tihu-switch` 资料。
- Tihu-Switch 使用独立的数据目录、`tihu-switch://` 协议和默认路由端口 15723。两款产品共用一台电脑时，先退出或释放原有路由，再在另一款产品中启用对应配置。保存配置后仍需手动启用。
- 通过「快速配置」接入时，先选择应用，填入平台地址和自己的 API Key，获取模型并检测。检测可能产生费用。保存后需手动启用。[平台接入指南](https://api.tihujianzhi.com/buy/keys#guide)

## 核对安装包

上方的两个固定下载入口会随正式版更新。以下校验值对应 [Tihu-Switch_1.4.0_x64-setup.exe](https://github.com/DuouTech/tihu-switch-releases/releases/download/v1.4.0/Tihu-Switch_1.4.0_x64-setup.exe)，文件大小为 17,207,672 字节。

`SHA256 8a428dea591f2f2644a5a46b9ee56ba2ac958552923c6c7a6692fa361d606ed0`

本版安装器和签名已通过公开下载核验。客户端使用独立的 Tauri 更新公钥和 [stable 清单](https://raw.githubusercontent.com/DuouTech/tihu-switch-releases/main/channels/stable/latest.json) 验签。安装器未附 Windows Authenticode 发布者证书。

## 发行文件

GitHub 是正式发行源，CNB 每 30 分钟检查新版本。[查看镜像任务](https://cnb.cool/duoutech/tihu-switch/-/builds)。同步出现延迟时，可从上方 GitHub 入口下载。

版本安装器与固定文件名 `Tihu-Switch_x64-setup.exe` 对应同一份内容。发行附件还包括更新签名、更新清单、两个校验文件、中文说明和 MIT 许可。GitHub 自动生成的 Source code 压缩包仅包含本分发仓库资料。请使用上方的 Windows 安装包。

本项目保留 CC Switch 作者版权、MIT 许可和第三方署名。

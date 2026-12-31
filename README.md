# 嘉Jaykou · Codex 一键部署

**当前版本：v1.0.0**（2026-12-27 发布）· 最新包见 [Releases](../../releases)

Windows 一键安装包 —— 装好 Codex 中文版（走 `api.rgagi.cn` 中转）＋ 几个常用 agent 工具。

## 下载

到 [Releases](../../releases) 页面下载：

| 文件 | 大小 | 说明 |
|---|---:|---|
| `Jaykou-Codex-OneClick-v5.zip` | 916 MB | **主包**：启动台 + Codex 一键部署 + Antigravity 离线包 |
| `Jaykou-Optional-Pack.zip` | 455 MB | 可选组件离线包：Orca / Magpie 等 |

校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)，下完可以对一下（也等于 GitHub Release 上显示的 digest）。

## 怎么用

1. 解压整个文件夹（不要在压缩包里直接双击）
2. 双击 `开始安装.bat`
3. 弹出的启动台会按本机情况自动勾好，点「开始安装」，等它跑完
4. Codex 主包会弹窗 → 填 `api.rgagi.cn` 的 Key → 一路下一步

包内 `使用说明.txt` 有更详细的说明。

## 会装什么

- **Codex 全家桶**：Codex 中文版，模型走嘉Jaykou 中转（`provider=jaykou`）
- **Antigravity**：主包已内置离线安装包
- **Orca / Magpie / ego lite / browser-use**：缺哪个装哪个（走 GitHub 在线下载）
- 把可选包里的 exe 丢进主包 `packages\` → 全离线安装

## 系统要求

- Windows 10 / 11 x64
- 安装过程会弹 UAC，点允许
- 能访问 `api.rgagi.cn`（中转接口）

## 包内结构

```
嘉Jaykou-一键安装/
├─ 开始安装.bat                      ← 双击这个
├─ launcher.ps1                      ← 启动台（勾选 / 下载源 / 日志）
├─ install-kit.ps1                   ← 组件安装脚本
├─ 嘉Jaykou-Codex一键部署-v1.0.exe    ← Codex 主部署包
├─ packages/                         ← 离线安装包（已带 Antigravity）
├─ mirror.txt / sub.txt / netdisk.txt ← 可选配置（镜像地址 / 订阅 / 网盘链接）
└─ 使用说明.txt
```

## 常见问题

- **杀软报警？** 安装会改系统（装程序、写环境变量、写 Codex 配置），弹窗选允许。
- **安装日志在哪？** 同目录 `install-kit.log`；启动台里「看日志」也能直接打开。
- **下载源怎么选？** 启动台里有四档：自动（本地 → 镜像 → 官方）/ 只用本地离线包 / 只用镜像 / 只用官方源。

## 说明

第三方分发页。安装包在第三方一键安装器基础上改造：换品牌、指向自建中转 `api.rgagi.cn`、移除原内置的 VPN 隧道。仅供本产品用户使用。

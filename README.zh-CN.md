<div align="center">

<img src="app-icon.png" alt="SideInstaller" width="120" />

# SideInstaller

**直接在 iPhone 上安装 SideStore 和 LiveContainer —— 无需电脑。**

[![Install](https://img.shields.io/badge/Install-SideInstaller-2ea44f?style=for-the-badge)](https://sideinstaller.net/)
[![Version](https://img.shields.io/badge/version-2.4.1-2669ed?style=for-the-badge)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-iOS-lightgrey?style=for-the-badge&logo=apple)](#要求)
[![License](https://img.shields.io/badge/license-Custom-orange?style=for-the-badge)](LICENSE.md)

🌐 **Language / 语言:** [English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Tiếng Việt](README.vi.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português](README.pt-BR.md) · [Türkçe](README.tr.md)

</div>

---

> [!CAUTION]
> **只从官方来源安装 SideInstaller。**
>
> 本项目是开源的，这意味着任何人都可以 fork 代码，插入窃取凭据的程序，把你的 Apple ID 和密码上传到他们自己的服务器，重新构建并以相同的名称和图标重新分发。一个恶意 fork 从外观上看与真正的应用完全无法区分。
>
> 我发布的**唯一**构建版本是：
> - **网站：** https://sideinstaller.net/
> - **代码仓库：** https://github.com/FrizzleM/SideInstaller
>
> 无论看起来多么官方，都不要从任何其他网站、AltStore 源、Telegram 频道、Discord 服务器、应用仓库或镜像安装 SideInstaller。未经明确同意重新分发我的构建版本也违反[许可协议](LICENSE.md)。
>
> 有一个名为“sideinstaller.com”的假冒网站。这个网站**不合法**，很可能提供恶意软件。请务必只从上面列出的**官方来源**下载。

> [!NOTE]
> **关于这个 fork —— 仅翻译文档。** 这个 fork 唯一的存在就是翻译和澄清这些说明。它构建并发布**不含任何应用二进制文件**；每个下载链接仍然指向上面的官方来源。此处的应用源代码未经修改。请始终从 https://sideinstaller.net/ 获取真正的应用 —— 绝不要从 fork、镜像或重新签名的 IPA 获取。

---

## 它是什么

SideStore 和 LiveContainer 目前是 iOS 上侧载的最佳方式。但其中有一个大问题：安装它们需要电脑，而很多人并没有电脑。这就是我制作 SideInstaller 的原因 ——
一款免费开源的 iOS 应用，可以直接在你的 iPhone 上安装它们，无需电脑。

SideInstaller 在设备上完成整个设置流程。它负责处理通常需要你接入电脑、运行桌面工具的配对、配置文件和安装步骤，全部由手机上运行的单个应用完成。完成后，你会得到一套完整可用的
SideStore 和 LiveContainer，可以随时用于侧载自己的应用。

整个设计都追求简单。没有复杂的配置，没有命令行，也不需要理解底层任何机制。你只需打开应用，按几个步骤操作，剩下的交给它完成。对于任何曾经想侧载却没有 Mac 或电脑的人来说，这消除了入门时最大的障碍。

而且因为它是开源的，你不必只听我的话。完整代码任何人都可以阅读、审计或贡献，因此你可以确切地看到设备上运行着什么。

## 要求

- 运行 **iOS 27+** 的 iPhone 或 iPad（若在电脑上制作配对文件，可使用 **iOS 17.4+**；从 **iOS 26.4** 起，需[远程配对文件](#ios-264-至-26x-远程配对文件)）
- **Wi-Fi**（仅首次需要）
- **你的 Apple 账户凭据**（不收集）

## 如何使用它

[siboot](https://github.com/FrizzleM/siboot) 能从 iPhone 本身安装 SideInstaller，并用你的 Apple
账户签名：无需电脑，也无需证书。它在 a-Shell mini（或 a-Shell）中是一条命令，前提是 LocalDevVPN 已连接。你需要 **iOS 27 或更高版本**、Wi-Fi
和已打开的开发者模式。[sideinstaller.net](https://sideinstaller.net/install.html) 上也演示了相同的步骤。

1. **获取应用。** 安装 [a-Shell mini](https://apps.apple.com/app/id1543537943) 和 [LocalDevVPN](https://apps.apple.com/app/id6755608044)，两者在 App Store 均免费。完整 [a-Shell](https://apps.apple.com/app/id1473805438) 也可以使用。
2. **打开开发者模式** 到 设置 › 隐私与安全 › 开发者模式，然后重启。还没有？当 siboot 等待配对时它就会出现，等它开始等待配对时再打开即可。
3. **运行 siboot。** 连接 LocalDevVPN，然后打开 a-Shell mini，粘贴以下内容并按 Return：

   ```sh
   curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
   ```

   它会安装
   siboot 并在 a-Shell 中打开其页面。a-Shell 要求使用本地网络时，点按 **允许**。在“安装”选项卡中选择 SideInstaller 并点按 **安装**。首次运行时，它会让
   iPhone 与自己配对：点按 **开始配对**（Picture in Picture 会保持 siboot 运行并显示代码），打开 **设置 › 隐私与安全 › 开发者模式**，滚动到底部，点按
   **配对 siboot**，然后输入你的密码和 6 位验证码。设置显示已配对后返回 a-Shell（之后的运行会使用已保存的配对）。然后输入你的 Apple 账户电子邮件、密码和验证码。首次使用时，在
   **设置 › 通用 › VPN 与设备管理** 中信任你的 Apple 账户。siboot 运行期间保持 a-Shell 打开；之后只需在其中输入 `siboot`。
4. **打开 SideInstaller。** 连接 LocalDevVPN 后，用你的 Apple 账户登录，并点按 **安装 SideStore** 或 **安装 SideStore + LiveContainer**。

### 旧方法：企业证书

在 iOS 27 之前，或 siboot 对你不适用时，请改用 [sideinstaller.net/#legacy](https://sideinstaller.net/#legacy)
上的企业证书之一安装 SideInstaller，然后从第 4 步继续。

### 链接

SideInstaller 能打开三种 `sideinstaller://` 链接，并在对其中任何一个执行前都会先询问：

- `sideinstaller://install?url=<percent-encoded https link to an .ipa>` 会把 IPA 作为自定义 .ipa 下载并安装，用于从网站的一键安装。
- `sideinstaller://pairingFile?data=<base64 pairing file>` 会导入配对文件。SideStore 收到 `sidestore://pairing?urlname=sideinstaller` 请求时会回传一个配对文件 —— 这正是配对文件卡片上的 **从 SideStore 获取** 所做的事。
- `sideinstaller://certificate?data=<base64 PKCS#12>&password=<password>` 让 SideInstaller 从此时起使用该证书签名，前提是 Apple 已把它列入你 Apple ID 的证书列表。**使用 SideStore 的证书**（出现在“证书已存在”弹窗和证书页面上）会通过 `sidestore://certificate?callback_template=sideinstaller://certificate?data=$(BASE64_CERT)&password=$(PASSWORD)`（百分号编码）向 SideStore 请求它自己的证书，这样免费 Apple ID 的一个证书就能同时供两个应用使用。唯一不会再次询问的就是这条链接：SideStore 刚刚已经问过要不要导出它。

Discord 和大多数聊天应用只会让 `https://` 链接可点按，因此要在其中发布安装链接，请使用
`https://sideinstaller.net/open.html?url=<percent-encoded https link to an .ipa>`。该页面会显示 IPA
从哪里下载，并把它交给 `sideinstaller://install`，同时提供一个按钮，供 iOS 没有自动打开应用时使用。

### 快捷指令

SideInstaller 的工具是“快捷指令”应用中的操作，因此快捷指令、自动化、操作按钮或 Siri 都可以运行它们：

- **位置模拟：** Set Location（地图上选取的地点、一个地址，或来自另一个操作的位置）、Set Location to Coordinates、Set Location to Saved Place、Reset Location、Get Spoofed Location、Is Location Spoofed、Play GPX Route、Travel to Place（在 OpenStreetMap 上规划的路线，按步行、骑行或驾车并按各条道路的限速行进）、Stop Route、Save Place 和 Delete Saved Place。
- **侧载应用：** Get Sideloaded Apps（每个都显示到期日期和剩余天数）、Refresh All Apps 和 Refresh App。
- **安装：** Install App（SideStore、LiveContainer + SideStore、Madeira 或 AltStore，稳定版或 nightly）、Install IPA 和 Install IPA from URL。这些操作会打开 SideInstaller，因为安装过程中可能需要在那里停下来询问。
- **配对及其他：** Get Pairing File、Import Pairing File、Install Pairing File into Apps、Show Developer Mode in Settings、Is LocalDevVPN Connected、Connect LocalDevVPN 和 Get Activity Log。

其余操作在后台运行，通过 LocalDevVPN 进行，方式与应用自身页面相同，因此该隧道必须处于开启状态：在运行它们之前先连接（“快捷指令”的 Set VPN 操作可以做到），或者打开
**需要时打开 LocalDevVPN**，此时该操作会请求在 SideInstaller 中继续以连接它。通过快捷指令设置的位置会一直保持，直到执行 Reset
Location：SideInstaller 会继续在后台运行以维持它，就像你在应用中设置位置时一样。Siri 能识别“用 SideInstaller 将我的位置模拟到 *已存储的地点*”、“用
SideInstaller 重置我的位置”和“用 SideInstaller 刷新我的应用”。这些操作的名称是英文；运行时它们所说的内容则是 SideInstaller 的语言。


## 兼容性

| iOS | 是否兼容？ |
| --- | --- |
| 27+ | ✅ 可以 |
| 26.4 - 26.7 | ⚠️ 可以，但[需要远程配对文件](#ios-264-至-26x-远程配对文件)，而这需要一台电脑 |
| 17.4 - 26.3 | ⚠️ 可以，但[需要配对文件](https://docs.sidestore.io/docs/advanced/alternative#pairing)，而这需要一台电脑 |
| <17.4 | ❌ 不可以 |

### iOS 26.4 至 26.x：远程配对文件

从 iOS 26.4 起，一旦 lockdown 配对文件（来自 jitterbugpair、`pymobiledevice3 lockdown pair` 或 idevice_pair 的
**Lockdown**）通过 LocalDevVPN 连接，iPhone 就会切断它们，因此它们再也无法在 iPhone 上使用，无论它们多么新。远程配对（RPPairing）文件仍然可用：

1. 在 Mac、Windows 电脑或 Linux 电脑上，打开 [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases/latest) 并插入 iPhone。如有提示，点按 **信任**。
2. 选择这台 iPhone，选择 **Remote pairing**，点击 **Create**，并保持 iPhone 解锁直到完成。
3. 点击 **Save to file…**，并通过 AirDrop、iCloud 云盘或数据线将文件发送到 iPhone。
4. 在 SideInstaller 中，点按 **导入配对文件**（或 **更换**）并选择它。

从 [iLoader](https://github.com/nab138/iloader) 导出的配对文件（**管理配对文件** › **导出**）包含这两种类型，同样可以使用。


## SideInstaller 安全吗？

SideInstaller 的设计就兼顾安全与隐私。该应用完全在本地运行且开源，任何人都可以检查它到底做了什么。

**你的 Apple 凭据绝不会离开你的设备。** 它们仅在本地使用，仅用于为你的应用签名和安装，绝不会以任何方式传输、记录或收集。

**没有服务器、没有分析、没有账户。** 什么也不会被收集，也没有什么需要注册。

**完全可审计。** 它的每一行都可以在源代码中核实。

> [!WARNING]
> 以上所有内容对**这个**代码仓库以及从它发布的构建版本都是真实的。它**不**适用于 fork、重新签名的 IPA 或你在别处找到的副本 —— 它们可能被修改以窃取你输入的 Apple ID。如果你不是从 https://sideinstaller.net/ 获取的，就不要把你的凭据交给它。

## 项目结构

| 路径 | 内容 |
| :-- | :-- |
| `ios-app/` | SwiftUI 应用 —— 界面、安装引擎、证书处理、翻译 |
| `ios-live-activity/` | 在灵动岛和锁屏上绘制配对码的小组件扩展 |
| `ios-tests/` | 应用的单元测试（`SideInstallerTests`） |
| `rust-core/` | 编译进 `SideInstallerFFI.xcframework` 的 Rust 核心 |
| `scripts/` | 构建、检查和发布脚本 |
| `.github/` | 用于检查拉取请求、构建未签名 IPA、将其发布为发行版并交给签名者的工作流 |

已签名构建版本和安装页面位于
[FrizzleM/SideInstaller-Signed](https://github.com/FrizzleM/SideInstaller-Signed)：它用每个证书为每次发行版的 IPA
签名，把签名后的 IPA 挂到自己的发行版上，并部署 [sideinstaller.net](https://sideinstaller.net/)。两个仓库都不会提交任何 IPA。

siboot 负责[从 iPhone 本身](#如何使用它)安装 SideInstaller，位于
[FrizzleM/siboot](https://github.com/FrizzleM/siboot)。自 2.0.0 起它是 a-Shell 上的 Python
程序，自带独立引擎，因此这里的改动不会影响它。它已废弃的 rootshell 构建版本会通过一个固定在单个提交的子模块，构建本仓库中自带的 crate。

## 参与贡献

欢迎提交 Issue 和拉取请求。如果你要报告错误，请附上你的 iOS 版本、应用版本以及失败发生的步骤。

每次拉取请求都会由 `checks` 工作流检查：Rust 测试和 clippy、带应用单元测试的模拟器构建，以及翻译（在应用中添加字符串，需在每个 `ios-app/*Strings.swift`
中有对应条目）。在 Mac 上也能用 `scripts/test-rust.sh`、`scripts/check-ios.sh`（在干净克隆中运行，因为它会生成 Xcode 项目）和
`scripts/check_translations.py` 执行同样的检查。

## 许可协议

参见 [LICENSE.md](LICENSE.md)。简而言之：只要署名，你就可以为非商业目的阅读、修改和分享**源代码**。重新分发官方构建版本（IPA）或以任何形式将本项目商业化都需要书面许可。

<div align="center">

**SideInstaller by [FrizzleM](https://github.com/FrizzleM)** · 本 fork 中的文档翻译为社区贡献；应用版权仍归 FrizzleM
所有。

</div>
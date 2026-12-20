# HomDesk

[繁體中文](#homdesk-繁體中文)

HomDesk is a self-hosted remote desktop for your own Windows PC. Install it
on the PC once; then open the address it shows in a browser on your phone,
tablet or laptop. Nothing needs to be installed on the viewing device, and
the picture and your input go straight between your own devices.

**Download:** <https://devinkwu.hom.tw/homdesk-releases/> (or the
[Releases](https://github.com/DevinKWu/homdesk-releases/releases) of this
repository).

## What it does

- Every screen: switch screens, open each in its own tab, or see all of them
  at once and move windows between them.
- Low latency: H.264 from the PC's hardware encoder over WebRTC.
- Only paired devices can connect: one-time pairing codes, optional passkeys,
  and a notice on the PC while someone is connected.
- Files both ways, clipboard text and the PC's sound.
- Runs as a Windows service, so the lock screen and administrator prompts
  work remotely.
- Updates itself from Settings › About; only versions signed with HomDesk's
  key are installed.

## Requirements

- The PC: Windows 10 (version 2004 or later) or Windows 11, 64-bit.
- The viewing device: a recent Chrome, Edge, Safari or Firefox.
- Both on the same network, or connected through a VPN.

**Connecting from outside:** HomDesk is made for your own network. To connect
from elsewhere, bring your own VPN, such as Tailscale. Never open its port to
the internet.

The source code is not public; this repository holds the download page and
the released files.

---

# HomDesk（繁體中文）

HomDesk 是自架的 Windows 遠端桌面。在電腦上安裝一次，之後用手機、平板或筆電的瀏覽器
打開它顯示的網址就能操作。觀看的裝置不必安裝任何東西，畫面和操作直接在你自己的裝置之間傳送。

**下載：** <https://devinkwu.hom.tw/homdesk-releases/>（或這個 repo 的
[Releases](https://github.com/DevinKWu/homdesk-releases/releases)）。

## 功能

- 每個螢幕都看得到：切換螢幕、每個分頁各看一個螢幕，或一次看到全部螢幕，把視窗移到另一個螢幕。
- 低延遲：用電腦的硬體編碼器產生 H.264，透過 WebRTC 傳送。
- 只有配對過的裝置能連：一次性配對碼、可選用 passkey，有人連線時電腦上會顯示提示。
- 雙向傳送檔案、剪貼簿文字和電腦的聲音。
- 以 Windows 服務執行，鎖定畫面和系統管理員權限的提示也能遠端操作。
- 在設定的「關於」自動更新，只會安裝用 HomDesk 金鑰簽章的版本。

## 系統需求

- 被操作的電腦：Windows 10（2004 版以後）或 Windows 11，64 位元。
- 觀看的裝置：新版 Chrome、Edge、Safari 或 Firefox。
- 兩邊在同一個網路，或透過 VPN 連線。

**從外面連線：** HomDesk 是為自己的網路設計的。要從外面連，請自備 VPN（例如 Tailscale），
不要把它的連接埠開放到網際網路。

原始碼沒有公開；這個 repo 放的是下載頁和發佈的檔案。

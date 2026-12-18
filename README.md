# Exult for zh — 《創世紀 7》繁體中文化整合版

以開源引擎 [Exult](https://exult.info/) 為基礎，為《創世紀 7：黑月之門》（Ultima VII: The Black Gate）與《創世紀 7 第二部：巨蛇之島》（Ultima VII Part 2: Serpent Isle）加入完整的繁體中文支援，讓玩家能以中文暢玩這兩部經典 RPG。

> 本專案不包含遊戲本體資料。遊玩前請先準備正版《創世紀 7》遊戲檔案（STATIC 資料夾）。

## 功能特色

- **雙部曲繁體中文化**：黑月之門與巨蛇之島的對話腳本、物品名稱、法術書、系統訊息全面中文化，開箱即用。
- **中／英文動態切換**：在遊戲內選單（SETUP → Game Display → Language）即可即時切換中英文本，無需手動替換檔案、無需重新啟動。
- **中文設定選單（Chinese Setup）**：遊戲內即時預覽調整字型、陰影、行距等中文顯示設定，支援自動掃描 TTF 字型。詳見 [README_Chinese_Setup.md](README_Chinese_Setup.md) 與 [README_Chinese_Config.md](README_Chinese_Config.md)。
- **翻譯術直接渲染**：施放翻譯術或閱讀招牌、碑文時，盧恩／蛇行文字的翻譯結果直接渲染在原本的標牌與卷軸上。
- **原生 K 鍵（鎖匙圈）支援**：無需額外安裝 MOD。
- **介面中文化**：中文化 Logo、「開啟新旅程」介面等。

## 下載與安裝

- **整合包（推薦）**：至 [Releases](https://github.com/pmanyeh/Exult-for-zh/releases) 下載最新版（目前為 v1.6.4，提供 PC／Mac 可攜版）。
  - 新玩家：將兩個遊戲的 `STATIC` 資料夾整個複製到對應的 `Ultima_7` 與 `Ultima_7_SI` 資料夾即可開玩。
  - 舊玩家更新：解壓縮並完全覆蓋先前檔案（含 `Exult.cfg`），進遊戲後重新調整顯示設定即可，存檔不受影響。
- **只更新腳本**：黑月之門與巨蛇之島的腳本（USECODE）另有獨立 Release，見下方「專案組成」。

## 專案組成

本專案由三個 Repo 組成，文本與引擎分開維護，以便共筆協作翻譯：

| Repo | 內容 |
|---|---|
| [Exult-for-zh](https://github.com/pmanyeh/Exult-for-zh)（本 Repo） | 引擎：Exult 的中文化修改（中文渲染、語言切換、設定選單等）與整合包發布 |
| [Ultima7-BG-zh-TW](https://github.com/pmanyeh/Ultima7-BG-zh-TW) | 黑月之門繁體中文腳本（文本正式來源） |
| [Ultima7-SI-zh-TW](https://github.com/pmanyeh/Ultima7-SI-zh-TW) | 巨蛇之島繁體中文腳本（文本正式來源） |

發佈用 `USECODE` 由腳本 Repo 的 `zh_scripts` 以 `ucc -o USECODE main.es` 編譯產出。本 Repo `tools/ucxt/output/` 是拆分前的工作輸出區，定位說明見該目錄的 README。

## 文件

- 中文設定選單說明：[README_Chinese_Setup.md](README_Chinese_Setup.md)
- 字型進階設定指南：[README_Chinese_Config.md](README_Chinese_Config.md)
- v1.6 變更說明：[Exult_for_zh v1.6變更說明.md](Exult_for_zh%20v1.6%E8%AE%8A%E6%9B%B4%E8%AA%AA%E6%98%8E.md)
- 上游 Exult 文件：[README](README)、[INSTALL](INSTALL)、官方網站 <https://exult.info/docs.html>
- 建置指南：[Exult_VS_Build_Guide.md](Exult_VS_Build_Guide.md)（Visual Studio）、[README.windows](README.windows)、[README.macOS](README.macOS)

## 參與與回報

- 譯文修正與共筆：請至對應的腳本 Repo（BG／SI）提出。
- 引擎問題與整合包回報：歡迎在本 Repo 開 Issue。
- 玩家回報是讓這個專案變好的重要來源（例如 v1.6.4 修正的六分儀經緯數字對調，即由玩家回報發現）。

## 致謝

- 上游 [Exult](https://exult.info/) 團隊與所有貢獻者，本專案站在他們的引擎之上。
- **Joe Wu**：提供中／英文動態切換的思路與建議。
- **建銘**：中文化 Logo 與「開啟新旅程」介面協助。
- **Herroyuihk Wu**：回報六分儀經緯數字對調問題（v1.6.4 已修正）。
- 所有回報問題與提供意見的玩家。

## 授權

本專案程式碼沿用上游 Exult 的授權：GNU General Public License v2（見 [COPYING](COPYING)）。《創世紀 7》（Ultima VII）為其權利人的商標與著作，本專案不散布遊戲資料，僅提供引擎修改與中文化腳本。

## 關於上游

Exult 是讓《創世紀 7》能在現代作業系統上遊玩的開源引擎（C++／SDL，支援 Linux、macOS、Windows 等平台），完整支援黑月之門與巨蛇之島。本 Repo 是其繁體中文化分支；上游的原始說明與文件保留於本 Repo 的 [README](README) 與 [INSTALL](INSTALL) 等檔案，最新資訊見 <https://exult.info/>。

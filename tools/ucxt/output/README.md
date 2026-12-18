# 關於本目錄（tools/ucxt/output）

本目錄是專案早期的工作輸出區。專案進行到中途時，文本工作已獨立拆分出去，以利未來用共筆方式協作翻譯；本 Repo（Exult-for-zh）專注於引擎修改。

## 文本的正式來源

遊戲腳本與譯文的正式來源（source of truth）是以下兩個 Repo，**不是**本目錄：

- 黑月之門：https://github.com/pmanyeh/Ultima7-BG-zh-TW
- 巨蛇之島：https://github.com/pmanyeh/Ultima7-SI-zh-TW

發佈用的 `USECODE` 由上述兩個 Repo 的 `zh_scripts` 以 `ucc -o USECODE main.es` 編譯產出，並隨各 Repo 的 Release 與整合包發布。

## 本目錄的定位

- `bg_translation/`、`si_translation/` 等子目錄是拆分前留下的工作副本（殘留），內容可能落後於腳本 Repo，**請勿**以此編譯發佈版 `USECODE`，也請勿在此修改譯文。
- 譯文修正請到對應的腳本 Repo 進行。
- 本目錄保留是為了 ucxt 抽取流程與歷史紀錄；若重新執行 ucxt 抽取，輸出仍會產生在此，之後應同步到腳本 Repo 再進行翻譯與編譯。

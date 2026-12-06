# Ace6T-Overdrive
專為一加 Ace 6T 打造的賽博龐克風格溫控突破與性能釋放工具。Cyberpunk-style thermal bypass and performance tuning tool for OnePlus Ace 6T.
# 🚀 ADRENO-829 OVERDRIVE v9.12

> 專為一加 Ace 6T 打造的「賽博龐克風格」溫控突破與性能釋放工具。
> Cyberpunk-style thermal bypass and performance tuning tool exclusively for OnePlus Ace 6T.

## 📖 專案簡介 / Introduction

這是一個專為 OnePlus Ace 6T (Adreno 829) 開發的原生 Android App。
**本工具不解鎖硬體物理超頻**，僅移除系統軟體層面的限制（如溫控降頻、後台冗餘），讓手機發揮 100% 原廠應有的硬體實力。採用沉浸式終端機（Terminal）UI，結合 KernelSU 實現一鍵性能釋放與完美還原。

This is a standalone Android App designed to unleash the full potential of the OnePlus Ace 6T (Adreno 829). Built with a retro terminal UI, it provides a one-click solution for thermal bypass, CPU/GPU scheduling, and network optimization.

## ✨ 核心特色 / Features

*   **🖥️ 沉浸式 Terminal UI / Immersive Terminal UI**：內建淺紅（假報錯）、暗紅（真報錯）與綠色（成功）的終端機輸出特效，給你最硬核的視覺體驗。 (Built-in light red (fake error), dark red (real error), and green (success) terminal output effects for the most hardcore visual experience.)
*   **🛡️ 安全至上 / Safety First**：執行前自動將原廠參數備份至 App 私有目錄 (`/data/data/com.ace6t.overdrive/files/`)，一鍵 RESTORE 完美還原，附帶震撼的還原小劇場。(Automatically backs up stock parameters to the app's private directory and restores them with a dramatic "Restore" sequence.)
*   **⚡ 9 階段底層優化 / 9-Stage Optimization**：
    *   Stage 01: 突破軟體溫控策略 (`sconfig`) / Bypass software thermal policy
    *   Stage 02: GPU 按需調度 (`ON-DEMAND`) / GPU On-Demand scheduling
    *   Stage 03: 低功耗 RAM 與 Swappiness 調校 / Low-power RAM & Swappiness tuning
    *   Stage 04: 停用冗餘 OTA / 商店 / 遊戲助手 / Disable redundant OTA/Market/Game Space
    *   Stage 05: 開啟 BBR 網路擁塞控制 / Enable BBR network congestion control
    *   Stage 06: 觸控回報與輸入排程優化 / Touch reporting & input scheduling optimization
    *   Stage 07: 維持當前螢幕刷新率策略 / Preserve current refresh rate strategy
    *   Stage 08: 音訊延遲與排程優化 / Audio latency & scheduling optimization
    *   Stage 09: CPU 調度器切換至 `schedutil` / Switch CPU governor to `schedutil`
*   **🤝 完美兼容 FAS-RS / FAS-RS Compatible**：本 App 負責解除系統底層限制，解除後交給 FAS-RS 進行精準的動態幀率調度。(This app bypasses system limits, then lets FAS-RS handle dynamic frame rate scheduling.)

## 🛠️ 前置需求與適用機型 / Requirements & Compatibility

*   **適用機型 / Supported Device**：OnePlus Ace 6T (Adreno 829)
*   **其他機型 / Other Devices**：因為我只有一台 Ace 6T，其他機型（如 Adreno 840/850 等）我沒錢買來測試。**你可以下載試試看，但我不保證會不會把手機變成磚塊。** 如果你發現報錯路徑不一樣，歡迎提 Issue 告訴我，但我才 15 歲，不一定會修。 😂
    *(Because I only have one Ace 6T, I have no money to buy other devices (like Adreno 840/850) for testing. **You can download and try it, but I don't guarantee it won't brick your phone.** If you find different error paths, feel free to open an Issue, but I'm only 15 and might not fix it. 😂)*
*   **Root 權限 / Root Access**：KernelSU / Magisk (需授予 `su` 權限 / Requires `su` permission)
*   **環境 / Environment**：Shizuku (選用，用於臨時 Root / Optional, for temporary root)

## 📌 版本號更新規則 / Versioning Rule

本專案採用獨特的雙軌版本號命名規則，請在更新前確認版本差異：

*   **`+0.1` (例如：v9.12 -> v9.13)**：
    *   **說明**：底層優化、Bug 修復、UI 微調。
    *   **建議**：可以直接覆蓋安裝，安心按 `INJECT` 即可。
*   **`+1.0` (例如：v9.13 -> v10.0)**：
    *   **說明**：重大新功能加入、架構調整。
    *   **建議**：**⚠️ 看到此版本，請務必先按 `RESTORE` 恢復原廠設定，再進行 App 更新！** 避免新舊底層節點衝突導致系統異常。

---

This project uses a unique versioning rule. Please check the version difference before updating:

*   **`+0.1` (e.g., v9.12 -> v9.13)**:
    *   **Meaning**: Under-the-hood optimizations, bug fixes, or UI tweaks.
    *   **Advice**: Safe to overwrite install. Just hit `INJECT` and enjoy.
*   **`+1.0` (e.g., v9.13 -> v10.0)**:
    *   **Meaning**: Major new features or architecture changes.
    *   **Advice**: **⚠️ When you see a major version bump, ALWAYS hit `RESTORE` to revert to stock first, then update the app!** This prevents node conflicts that could cause system crashes.

##* 🛡️ **零分區修改 & 臨時 Root 友善 / Zero-Partition Touch & Temp-Root Safe**：
  * 本工具採用純執行期（Runtime）動態調校，**絕不修改 `boot`、`init_boot`、`system` 或 `vendor` 等任何系統分區**，不觸發 AVB 啟動校驗，重啟手機即可自動恢復出廠狀態（零變磚風險，未解鎖 BL 的臨時 Root 機型亦可安心使用）。
  * **定位說明**：為了換取極致安全性與輕量化，本工具僅做「進遊戲前的靜態環境解限制」（重啟後失效，實用性偏輕量基礎），不取代 `fas-rs` 等常駐型動態調度模組。
  * *(This tool performs runtime-only parameter tuning and **NEVER modifies `boot`, `system`, or `vendor` partitions**. Rebooting automatically reverts all changes with zero brick risk—safe even for locked-bootloader temporary-root devices. Note: Designed strictly as a lightweight pre-game environment unlocker rather than a persistent heavy scheduler.)*

## ⚠️ 免責聲明 / Disclaimer

**USE AT YOUR OWN RISK! 請自行承擔風險！**
本專案涉及 Root 權限與底層系統修改，可能導致設備發熱、耗電增加甚至硬體損壞（如虛焊）。開發者不對任何設備損壞、資料遺失或保固失效負責。請確保你了解自己在做什麼，並建議搭配散熱背夾使用。

This app involves root access and deep system modifications. It may cause device overheating, battery drain, or hardware damage. The developer is not responsible for bricked devices or voided warranties. Please use a cooling fan for heavy gaming.

## 💡 使用方法 / Usage

1.  確保手機已獲取 Root 權限。/ Ensure your device is rooted.
2.  打開 App，點擊 **⚡ INJECT** 進入性能釋放模式。/ Open the app and tap **⚡ INJECT**.
3.  打完遊戲或日常使用時，點擊 **↺ RESTORE** 恢復原廠溫控與調度狀態。/ Tap **↺ RESTORE** after gaming to revert to stock state.

## 📢 更新提醒 / Update Notice

⚠️ **本 App 為純本地無聯網工具，無自動檢查更新功能。請自行關注 GitHub Releases 頁面。若遇到大版本（+1.0）更新，請務必先按 `RESTORE` 恢復原廠。開發者只有 15 歲，寫聯網代碼太麻煩了，請見諒。😂**

⚠️ **This app is a purely local, offline tool with NO auto-update checker. Please keep an eye on the GitHub Releases page yourself. When a major version (+1.0) is released, always hit `RESTORE` first. The 15-year-old developer is too lazy to write networking code, please understand. 😂**

---
*Created with Deepseek and Gemini AI. (This README was also written by Deepseek, because I have no idea what to say)*
*BTW, the developer is only 15 years old. I hope there won't be too many bugs!*
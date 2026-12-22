# Leah Forge｜白話開發助手

[**下載完整分享包（ZIP）**](https://github.com/Leah-ps/leah-forge/releases/latest/download/Leah-Forge.zip)　·　[線上看四頁教學](downloads/Leah-Forge-Guide.pdf)　·　[只下載教學（PDF）](https://github.com/Leah-ps/leah-forge/releases/latest/download/Leah-Forge-Guide.pdf)

**說出你想看到的結果，讓 Codex 幫你做出來，再一起確認它真的能用。**

Leah Forge 是給沒有程式背景的人使用的 Codex 技能。你可以說「手機上按了沒反應」，不用先知道哪一段程式出了問題。它會用繁體中文說明查到什麼、建議怎麼處理，以及哪些地方還沒測到。

## 第一次安裝

請準備 Windows 或 Mac 電腦，以及能使用 Codex 的帳號。下載分享包不用登入 GitHub。還沒有 Codex 的話，先安裝 [ChatGPT 桌面版](https://chatgpt.com/download/)，登入自己的帳號後選擇 Codex。

1. **下載並解壓縮。** 點上方的「下載完整分享包」。Windows 請在 ZIP 上按右鍵，選「全部解壓縮」。Mac 請連按兩下。
2. **打開教學。** 先讀 `00-先讀我.pdf`。在 Codex 開啟同時看得到這份教學和 `leah-dev` 的資料夾。
3. **複製一段話。** 打開 `01-複製用語.txt`，把第 1 段貼給 Codex。等安裝完成後，在新對話的技能清單找 `Leah Forge` 或 `leah-dev`。
4. **試做一個網頁。** 選好助手，依序貼上第 2、3 段，用 `02-練習名單.txt` 試做報名網頁。5 筆資料中，A02 重複一次，兩位同名的小雨都要保留。結果應該有 4 筆。

如果直接下載沒有反應，可以改用[備用分享包](https://raw.githubusercontent.com/Leah-ps/leah-forge/main/downloads/Leah-Forge.zip)。分享包已包含教學和助手，不用另外下載原始碼。

## 第一次用，就從一句話開始

在 Codex 開啟要處理的資料夾，選取助手後，把下列情境換成自己的。若已透過技能選單選好助手，可以省略開頭的 `$leah-dev`。

**只想知道哪裡出錯**

> $leah-dev 我在手機上按「送出」後，畫面一直轉。請先查原因，用白話告訴我你看到什麼，先不要改。

**想做一個新工具**

> $leah-dev 幫我做一個本機用的報名表。填完名字和場次，按送出就能看到名單。先用假名字試，連按兩次也只能出現一筆。

**想知道修好了沒**

> $leah-dev 請在本機修好重複報名的問題，先不要上線。用同一組資料比較修改前後，也測看看兩個同名的人能不能分別報名。

**想學怎麼判斷**

> $leah-dev 帶我看這次為什麼會重複報名。先讓我猜問題在哪一步，再用你找到的證據教我怎麼判斷。

## 怎麼看驗收結果

假設你說「客戶說沒收到通知，後台卻顯示成功」，助手會分開確認系統有沒有送出、服務有沒有接到，以及測試收件人有沒有收到。若只能查到第二步，它會說明最後一步還沒確認。要重測時，只用你同意的測試對象。

想限制工作範圍，可以直接加上「只查原因」「只改本機」或「先不要發給客戶」。有需要時一併提供操作畫面，記得遮掉密碼和個人資料。

## 另一種安裝方式

如果只想安裝助手，手邊的 Codex 也有 Skill Installer，可以直接貼上這段。已經裝好的使用者不用再裝。

> 請用 $skill-installer 從 GitHub 的 Leah-ps/leah-forge 安裝 skills/leah-dev。若已經有同名技能，先保留原版並告訴我差異。

安裝後在新對話的技能清單搜尋 `leah-dev`。如果找不到，請先完整關閉 Codex 再重開。技能會沿用你在 Codex 中已有的專案權限，實際能測到哪一步取決於可用的設備、資料與服務。

[查看助手的工作方式](skills/leah-dev/SKILL.md) · [查看顯示名稱與啟用設定](skills/leah-dev/agents/openai.yaml)

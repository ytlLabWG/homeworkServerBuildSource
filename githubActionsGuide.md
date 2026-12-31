# 使用 GitHub Actions 打包教室作業繳交系統（Windows 64 位元）

## 準備

由本對話下載兩個檔案：

- homeworkServerBuildSource.zip：完整原始碼、16 個 Windows Python 3.12 x64 wheels，以及新增的 EXE 自我測試。**直接上傳，不要解壓縮。**
- buildWindows.yml：已寫好的 GitHub Actions 工作流程。用記事本或 VS Code 開啟，等一下複製全文。

本方式完全在 GitHub 提供的 Windows 環境打包。教師電腦及進行網頁操作的電腦不必安裝 Python、Git 或打包套件。GitHub 打包時需要 Internet，但建置完成的正式教師端與學生端都在教室區域網路運作。

## 1. 先確認只使用免費額度

登入 GitHub，右上角頭像 → Settings → Billing and licensing（介面可能顯示 Billing and plans），查看 Usage、Budgets and alerts。

根據 GitHub 官方目前的說明（2026-12-31 查閱），GitHub Free 私人儲存庫每個月包含 US$12 計算額度及 500 MB 成品儲存額度；計算額度可與其他合資格功能共用。標準 Windows x64 runner 為每分鐘 US$0.010 的額度消耗率。本工作流程單次 Windows 工作最多 15 分鐘，正常一次至多約 US$0.15 計算額度，並非額外付費金額。仍需有足夠的剩餘額度和儲存額度。

**不要新增付款方式、不要升級方案。** 官方指出沒有有效付款方式時，免費計算額度耗盡即停止。若帳號已綁付款方式，請在執行之前確認 GitHub Actions 的付費預算為零、可達上限時停止使用（個人預算本身會硬停止，組織需確認相關設定）；若介面不允許零額度或無法確認硬限制，先不要執行。不要任意移除其他學校服務使用的付款方式。檢查 GitHub Actions 成品儲存量也仍在免費範圍內。若使用組織帳號，可能需由組織擁有者確認。

官方說明：
- https://docs.github.com/en/billing/concepts/product-billing/github-actions
- https://docs.github.com/en/billing/how-tos/set-up-budgets

## 2. 建立新的 Private repository

1. 開啟 https://github.com/new 並登入。
2. Repository name：homeworkServer（可自訂名稱）。
3. Visibility：Private（私人）。
4. 開啟 Add a README file，建立預設分支（通常 main）。
5. 按 Create repository。

不使用學生教材的既有 repository，也不要使用 Public，因為程式含教室 IP 與收件路徑設定。請勿上傳學生作業、實際座位個資、密碼、收件紀錄或 log。

## 3. 上傳原始碼 ZIP

在新的私人 repository 的 Code 頁面：

1. 點 Add file → Upload files。
2. 選擇或拖曳 homeworkServerBuildSource.zip，**保持 ZIP 原樣**。
3. Commit message：Add homework server source。
4. 選擇 Commit directly to the main branch（或目前預設分支），按 Commit changes。
5. 回到 Code，確認根目錄同層有 README.md 與 homeworkServerBuildSource.zip。

不要上傳舊的 homeworkServer.zip，因為本次增加了封裝後自我測試。

## 4. 建立工作流程檔案

務必在 repository 根目錄的 Code 頁面：

1. Add file → Create new file。
2. Name your file 欄位輸入完整路徑：

   .github/workflows/buildWindows.yml

3. 在電腦用記事本開啟下載的 buildWindows.yml，Ctrl+A、Ctrl+C。
4. 貼到 GitHub 的編輯區，確認有 name: Build Windows EXE，以及 on: workflow_dispatch。
5. 按 Commit changes，將變更提交到預設分支（main）。

完成後 repository 應為：

```text
homeworkServer/
├── README.md
├── homeworkServerBuildSource.zip
└── .github/
    └── workflows/
        └── buildWindows.yml
```

注意：若只把 buildWindows.yml 放在根目錄，GitHub Actions 不會辨識。在 Windows 請確認副檔名不是 .yml.txt。

## 5. 啟動一次雲端打包

1. repository 上方點 Actions。
2. 左側選 Build Windows EXE。
3. 若 Actions 被停用，請先依帳號政策啟用。若組織禁止所用官方 actions，請由管理員授權，不要繞過組織政策。
4. 點 Run workflow，分支選 main，再按綠色 Run workflow。只按一次。
5. 點新出現的工作紀錄，查看每個步驟。

工作流程只接受手動觸發，不會因為上傳、修改、PR 或排程自動執行；使用標準 windows-2022 x64 runner，一個工作，最多 15 分鐘。先檢查 wheel SHA256，建立隔離 venv，離線安裝相依套件，執行 21 項 unittest，使用 PyInstaller 產生單檔 EXE，執行封裝自我檢查，最後才上傳 artifact。

若任何一步紅色失敗，切勿重複按 Run workflow，先點進該步驟檢查錯誤。可將錯誤貼回 ChatGPT 協助修正，以免浪費免費額度。

官方操作：
https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow

## 6. 下載 Windows 成品

工作流程綠色勾勾後：

1. 點本次成功的工作紀錄（Summary）。
2. 滾到 Artifacts 標題。
3. 點 homeworkServer-windows-x64 下載 ZIP。成品僅保留 3 天，請及時下載。
4. 解壓縮，預期得到：

```text
homeworkServer.exe
config.json
seatMapping.csv
userGuide.md
smokeTest.json
sha256.txt
```

smokeTest.json 應顯示 ok: true，包含打包資源、Tcl、實際 HTTP 及中文巢狀檔案收件測試。sha256.txt 是 EXE 的 SHA256，可用 PowerShell Get-FileHash .\homeworkServer.exe -Algorithm SHA256 核對。SHA256 是完整性檢查，不代表數位簽章或獨立資安認證。

成功下載後，可從 GitHub Actions 的 artifact 列表刪除不再需要的成品，減少後續儲存佔用；已累積的儲存用量不會回溯取消。不要刪除源碼和工作流程。

官方操作：
https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts

## 7. 教師電腦執行

將解壓縮檔案複製到教師有寫入權限的資料夾（例如 D:\homeworkServer）。

雙擊 homeworkServer.exe。**不需要另外安裝 Python。**

教師端設定仍為暫定 IP 192.168.3.100、學生 IP 範圍 192.168.3.101–165、65 台、100 MB、8080、D:\Homework；全部可修改。直到實際座位資料確認前，seatMapping.csv 保持空表。

務必先在教師電腦測試本機網頁，再用一台學生電腦測試。教師端防火牆須允許限定教室網段的入站 TCP 8080。未簽署的 EXE 可能遇到學校安全政策阻擋，應依既有軟體審核程序，不應停用防毒或繞過 GPO。程式僅適合教室內網，非公開網站。

## 8. 驗證狀態

- 原始碼：Linux 環境 21 項測試全部通過。
- 本次新自我檢查：原始碼執行通過，驗證 Tcl、Flask & Waitress 及資源。
- 在隔離的 Linux Python 3.12 環境使用 PyInstaller 6.22.3 完成單檔封裝後，自我檢查亦通過（此為 Linux 執行檔測試，不是 Windows EXE）。
- YAML 已解析檢查，ZIP 結構與完整性已檢查。
- 尚未登入你的 GitHub 帳號或實際啟動 Windows workflow，故目前無法聲稱已產生 Windows EXE；等你的 workflow 跑完後，才有可下載的 EXE。
- 包裝自我檢查不等同 Windows GUI 點擊、Chrome/Edge 拖曳、教室防火牆及 65 臺併發實機驗證。

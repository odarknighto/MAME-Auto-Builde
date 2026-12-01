MAME Compiler GUI 2.1
Windows 10/11 x64，安裝 Python 3（含 tkinter），雙擊 Start.bat。
本機：安裝 MSYS2，更新套件（若要求關閉請再次執行更新），安裝編譯工具，下載原始碼，GO。原生 MAME debugger 預設包含，不需 SYMBOLS。
雲端：安裝 GitHub CLI (winget install GitHub.cli)，重新啟動 GUI。建立 GitHub repository，將 .github、build.sh、patches 上傳至根目錄。填 owner/name，登入、啟動編譯、查看紀錄、下載成果。雲端補丁需自行上傳 patches/*.patch；本機額外參數不會傳到雲端。
本機補丁使用 git apply，先檢查再套用。更新拒絕覆蓋已修改的 tracked files。編譯輸出位於原始碼目錄。完整編譯可能超過 runner 資源限制。
本版本未在 Windows 或 GitHub 實際編譯驗證。GUI 需 Python，非獨立 EXE。

V2.1 新增 y2（System Board Y2，MAME 0.285 起）及 neogeo_y2（合併編譯）。本機與雲端皆可選擇。更新既有 GitHub repository 的 build.sh 與 .github/workflows/build.yml。Y2 模擬仍不完整。

# Nuke Wrapper 套件跨平台實作指南

本文檔提供 Foundry Nuke 在混合作業系統下的標準 Wrapper `package.py` 實作程式碼，支援 Windows／Linux 藝術家工作站與算圖農場節點，採用 Windows／Linux 雙平台實體 Shim 取代 alias，並包含農場級的 `~/.nuke` 與暫存目錄隔離機制（Shim 與農場隔離行為尚待 Windows／Linux 實機驗證）。

---

## 一、檔案存放位置與 Shim 架構

### 1. 套件目錄樹
由於 Windows cmd 下的 `alias()` 是透過 `doskey` 實作，在非互動式命令列（如批次檔、Deadline 算圖 Worker）下會完全失效，在 PowerShell 中亦有引號路徑解析限制；而在 Linux 上，Rez 的 bash plugin 是以 `export -f` 函式實作 `alias()`，不是 `PATH` 內的實體可執行檔，若子行程並非透過 bash 啟動（例如非 bash shell 或 Python `subprocess` 直接呼叫），同樣會找不到指令。
**建議解法是在 Wrapper 內建跨平台實體 Shim，並依作業系統分置於 `bin/windows/` 與 `bin/linux/`**，避免 Windows 下的 Git Bash 等工具誤抓無副檔名的 POSIX 腳本：

```text
X:/rez-system/packages/nuke/ (Linux: /mnt/x/rez-system/packages/nuke/)
├── 15.1.1/
│   ├── package.py
│   └── bin/
│       ├── windows/
│       │   ├── nuke.cmd             # Windows 指令 Shim
│       │   ├── nukex.cmd
│       │   └── nukestudio.cmd
│       └── linux/
│           ├── nuke                 # Linux POSIX shell Shim (LF + chmod +x)
│           ├── nukex
│           └── nukestudio
└── 17.1.1/
    ├── package.py
    └── bin/
        ├── windows/
        │   ├── nuke.cmd
        │   ├── nukex.cmd
        │   └── nukestudio.cmd
        └── linux/
            ├── nuke
            ├── nukex
            └── nukestudio
```

### 2. Shim 腳本內容範例

兩平台的 Shim 皆不寫死執行檔名稱，改讀 `package.py` 匯出的 `NUKE_EXE`（例如 `Nuke15.1.exe` 或 `Nuke15.1`），並於偵測到 `STUDIO_NUKE_FARM_HOME` 時僅在啟動 Nuke 的局部環境中覆寫 `HOME`。工作站會清除繼承的 `STUDIO_NUKE_FARM_HOME`，避免誤用農場路徑。[Foundry 文件](https://support.foundry.com/hc/en-us/articles/207271649-Q100048-Locating-the-default-nuke-directory) 說明 Windows 未設 `HOME` 時會依 `HOMEDRIVE` 與 `HOMEPATH` 定位 `.nuke`。所有版本的 `bin/` 內容完全相同，新增版本時可直接複製整個 `bin/` 目錄。

#### Windows（`bin/windows/*.cmd`）

**`bin/windows/nuke.cmd`**：
```cmd
@echo off
setlocal
if defined STUDIO_NUKE_FARM_HOME set "HOME=%STUDIO_NUKE_FARM_HOME%"
"%NUKE_LOCATION%\%NUKE_EXE%" %*
```

**`bin/windows/nukex.cmd`**：
```cmd
@echo off
setlocal
if defined STUDIO_NUKE_FARM_HOME set "HOME=%STUDIO_NUKE_FARM_HOME%"
"%NUKE_LOCATION%\%NUKE_EXE%" --nukex %*
```

**`bin/windows/nukestudio.cmd`**：
```cmd
@echo off
setlocal
if defined STUDIO_NUKE_FARM_HOME set "HOME=%STUDIO_NUKE_FARM_HOME%"
"%NUKE_LOCATION%\%NUKE_EXE%" --studio %*
```

#### Linux（`bin/linux/*`）

檔案必須採用 Unix **LF** 換行並賦予可執行權限（`chmod +x bin/linux/*`），且 Linux NAS 掛載（NFS／CIFS）需保留可執行位元（不可掛載為 `noexec`）：

**`bin/linux/nuke`**：
```sh
#!/usr/bin/env sh
if [ -n "${STUDIO_NUKE_FARM_HOME:-}" ]; then
    export HOME="${STUDIO_NUKE_FARM_HOME}"
fi
exec "${NUKE_LOCATION}/${NUKE_EXE}" "$@"
```

**`bin/linux/nukex`**：
```sh
#!/usr/bin/env sh
if [ -n "${STUDIO_NUKE_FARM_HOME:-}" ]; then
    export HOME="${STUDIO_NUKE_FARM_HOME}"
fi
exec "${NUKE_LOCATION}/${NUKE_EXE}" --nukex "$@"
```

**`bin/linux/nukestudio`**：
```sh
#!/usr/bin/env sh
if [ -n "${STUDIO_NUKE_FARM_HOME:-}" ]; then
    export HOME="${STUDIO_NUKE_FARM_HOME}"
fi
exec "${NUKE_LOCATION}/${NUKE_EXE}" --studio "$@"
```

---

## 二、完整 `package.py` 程式碼

```python
# -*- coding: utf-8 -*-
name = "nuke"

# 版本命名採用標準 15.1.1（對應 Foundry 官方發行號 15.1v1）
# 避免 "15.1v1" 在 Rez 內部被拆成 [15, "1v1"] 導致 "nuke-15.1" 無法匹配
version = "15.1.1"

description = "Foundry Nuke DCC Wrapper Package (Default Installation)"

authors = ["Studio Pipeline Team"]

# Wrapper 僅為指標，禁止被本機快取系統複製
cachable = False

tools = [
    "nuke",
    "nukex",
    "nukestudio"
]

def commands():
    import os
    
    # 1. 由版本號 15.1.1 動態組裝 Foundry 官方安裝目錄命名 "15.1v1"
    # ver[0]=15, ver[1]=1, ver[2]=1 -> "15.1v1"
    v = this.version
    foundry_ver = f"{v[0]}.{v[1]}v{v[2]}"

    # 2. 依據作業系統解析官方預設安裝路徑
    if system.platform == "windows":
        nuke_root = f"C:/Program Files/Nuke{foundry_ver}"
    elif system.platform == "linux":
        nuke_root = f"/usr/local/Nuke{foundry_ver}"
    else:
        stop(f"不支援的作業系統架構: {system.platform}")

    # 3. 檢驗安裝實體是否存在（Fail Fast）
    if not os.path.exists(nuke_root):
        stop(
            f"[Rez Wrapper] 找不到 Foundry Nuke 安裝目錄！\n"
            f"預期路徑: {nuke_root}\n"
            f"請確認該機器是否已將 Nuke 安裝在官方預設路徑。"
        )

    # 4. 核心環境變數配置
    env.NUKE_LOCATION = nuke_root
    
    # 將 Nuke 官方根目錄加入 PATH (提供 Nuke15.1.exe / Nuke15.1 原生二進位)
    env.PATH.prepend(nuke_root)

    # 5. 跨平台實體 Shim 封裝（取代 Windows doskey alias 與 Linux bash export -f）
    if system.platform == "windows":
        # 匯出版本對應的執行檔名稱，供通用 Shim 讀取（15.1.1 -> Nuke15.1.exe）
        env.NUKE_EXE = f"Nuke{v[0]}.{v[1]}.exe"
        env.PATH.prepend("{root}/bin/windows")
    else:
        env.NUKE_EXE = f"Nuke{v[0]}.{v[1]}"
        env.PATH.prepend("{root}/bin/linux")

    # 6. 條件式農場隔離策略：僅在算圖節點隔離 ~/.nuke 與暫存目錄
    # Nuke 從 HOME 下讀取 .nuke/。Windows 未設定 HOME 時使用 HOMEDRIVE 與 HOMEPATH。
    # 為避免在 Rez 環境中全域覆寫 HOME 影響同環境內其他工具（SSH、Git、Rez 等），
    # 此處只匯出 STUDIO_NUKE_FARM_HOME，由實體 Shim 在啟動 Nuke 前局部覆寫 HOME。
    prefs_root = "/var/cache/farm-prefs" if system.platform == "linux" else "C:/farm-prefs"
    nuke_farm_home = f"{prefs_root}/nuke"
    nuke_farm_temp = f"{nuke_farm_home}/temp"
    if defined("STUDIO_FARM_NODE") and getenv("STUDIO_FARM_NODE") == "1":
        if not os.path.isdir(nuke_farm_home):
            stop(
                f"[Rez Wrapper] 找不到 Nuke 農場偏好目錄！\n"
                f"預期路徑: {nuke_farm_home}\n"
                f"請確認部署已預先建立並授權 Worker 寫入（見 02 第二節）。"
            )
        env.STUDIO_NUKE_FARM_HOME = nuke_farm_home
        env.NUKE_TEMP_DIR = nuke_farm_temp
    else:
        if defined("STUDIO_NUKE_FARM_HOME"):
            env.STUDIO_NUKE_FARM_HOME = ""
        if defined("NUKE_TEMP_DIR"):
            inherited_temp = os.path.normpath(getenv("NUKE_TEMP_DIR"))
            if os.path.normcase(inherited_temp) == os.path.normcase(nuke_farm_temp):
                env.NUKE_TEMP_DIR = ""
```

`17.1.1/package.py` 使用相同內容，只需將 `version` 改為 `"17.1.1"`。通用轉換邏輯會將 Rez 版本組成 Foundry 發行號 `17.1v1`，並匯出 `NUKE_EXE=Nuke17.1.exe`／`Nuke17.1` 供 Shim 使用，`bin/windows/` 與 `bin/linux/` 內的 Shim 無須修改。

---

## 三、環境變數與農場算圖陷阱

1. **捨棄 `alias()`，改用跨平台實體 Shim 腳本**：
   Rez 在 Windows cmd 環境下透過 `doskey` 實作 alias（非互動式算圖任務與 CI 中失效），在 PowerShell 亦有引號陷阱；Linux 的 bash plugin 則透過 `export -f` 建立 shell 函式，無法被非 bash 的 `subprocess` 直接當成執行檔呼叫。因此統一改在 Wrapper 內建 `bin/windows/*.cmd` 與 `bin/linux/*` 實體 Shim，由 `PATH` 直接尋址，不依賴 shell 的 alias 機制。

   > [!WARNING]
   > **Shim 與農場隔離尚待 Windows／Linux 實機驗證**
   >
   > 目前雙平台 Shim 與農場隔離設計尚未在實機完整實測。正式導入前，請分別在 15.1.1 與 17.1.1 上：
   > - Windows：於 `cmd`、PowerShell 與 Deadline（非互動批次）三種情境執行 `nuke`、`nukex`、`nukestudio`，確認參數（如 `-t`、`-x -F 1-100`）完整轉送與 `setlocal` 局部 `HOME` 隔離有效。
   > - Linux：確認 NAS 掛載未設 `noexec` 且 `bin/linux/*` 具 LF 換行與 `+x` 權限，並測試 bash 與非 bash `subprocess` 直接呼叫是否正常。

2. **Nuke 命令列參數 `-c` 誤區**：
   > [!WARNING]
   > **Nuke 的 `-c` 不是執行 Python 字串**
   >
   > 與標準 Python 的 `python -c "print(1)"` 不同，Nuke CLI 的 `-c <size>` 代表**設定快取記憶體大小（Cache Size）**。若要透過命令列執行 Python 腳本測試，必須建立一個實體 `.py` 檔案並以 `nuke -t test_script.py` 執行。
3. **無須手動設定 `LD_LIBRARY_PATH`**：
   Nuke 原廠二進位自帶完整的 RPATH 尋址機制，避免手動 prepend `LD_LIBRARY_PATH` 造成與外部工具的動態函式庫衝突。
4. **條件式農場隔離：`STUDIO_NUKE_FARM_HOME` 與 `NUKE_TEMP_DIR`**：
   - **切回工作站**：Rez 3.5.0 的 Python API 在沿用父環境副本時，`unsetenv()` 可能留下原值。Wrapper 改用空字串覆寫繼承的農場 HOME 標記，讓 Shim 保留工作站的 `HOME`。`NUKE_TEMP_DIR` 只有在正規化後與該平台的農場暫存路徑相符時才清空，其他自訂路徑會保留。
   - **為何不在農場常駐使用 `--safe`**：`--safe` 雖會略過 `~/.nuke`，但也會一併停用 `NUKE_PATH` 與第三方 OFX 外掛，會讓依賴工作室或專案工具的算圖失效，只適合排錯時手動使用。
   - **為何不直接在 `commands()` 全域覆寫 `HOME`**：在同一個 `rez-env` 中若同時執行其他工具（例如 Git、SSH 或呼叫 Rez 本身），全域修改 `HOME` 會波及這些程式。改由 `package.py` 匯出 `STUDIO_NUKE_FARM_HOME` 並由 Shim 在啟動 Nuke 前才局部改寫 `HOME`，即可將影響收斂在 Nuke 行程內（暫存目錄則透過 `NUKE_TEMP_DIR` 導向部署時預建的 `farm-prefs/nuke/temp`，見 02 第二節）。
   - **直接呼叫原生執行檔的限制**：若算圖外掛直接指定呼叫 `Nuke15.1`／`Nuke15.1.exe` 而繞過 `nuke` shim，`HOME` 不會被自動切換。農場派送腳本應統一呼叫 `nuke` shim（或由派送端明確設定 `HOME`）。
   - **授權機制**：`foundry_LICENSE` 用於指定 RLM 授權伺服器。若使用登入型授權，請以 Worker 身分檢查 [Foundry 登入權杖目錄](https://support.foundry.com/hc/en-us/articles/14178296382226-Q100681-How-to-fix-system-lock-Failed-to-lock-during-LicenseInterprocessLockTryGuard-in-Nuke-14-0-and-above)。Linux 預設使用 `$HOME/.local/share/Foundry/Tokens`，Shim 切換 `HOME` 後需確認新位置可用。Windows 預設使用 `%LOCALAPPDATA%\Foundry\Tokens`，單獨切換 `HOME` 不會改變此路徑。
   - **同機並發共用**：同一節點上的 Nuke 農場任務會共用 `farm-prefs/nuke`；需要逐任務隔離時由派送端另行處理。Windows／Linux 農場隔離行為尚待實機驗證。

---

## 四、驗證測試指令

### 1. 終端機無介面（Terminal 模式）測試
建立一個快速測試腳本並執行：

```powershell
# Windows（透過 rez-env 呼叫 bin/windows/nuke.cmd shim）
# PowerShell 5.1 的 Set-Content 預設以系統 ANSI code page 寫檔（繁中為 cp950），Python 3 讀取原始碼時會 SyntaxError，因此明確指定 UTF-8
Set-Content -Path "$env:TEMP\test_nuke.py" -Encoding UTF8 -Value "import nuke; print('Nuke 核心載入成功！版本:', nuke.NUKE_VERSION_STRING)"

rez-env nuke==15.1.1 -- nuke -t "$env:TEMP\test_nuke.py"
rez-env nuke==17.1.1 -- nuke -t "$env:TEMP\test_nuke.py"
```

```bash
# Linux（透過 rez-env 呼叫 bin/linux/nuke shim）
cat <<'EOF' > /tmp/test_nuke.py
import nuke
print("Nuke 核心載入成功！版本:", nuke.NUKE_VERSION_STRING)
EOF

rez-env nuke==15.1.1 -- nuke -t /tmp/test_nuke.py
rez-env nuke==17.1.1 -- nuke -t /tmp/test_nuke.py
```

預期輸出（15.1.1 與 17.1.1 依序為）：
```text
Nuke 核心載入成功！版本: 15.1v1
Nuke 核心載入成功！版本: 17.1v1
```

### 2. 農場渲染命令驗證
```bash
rez-env nuke==15.1.1 -- nuke -x -F 1-100 /mnt/x/jobs/comp/shot010_comp.nk
```

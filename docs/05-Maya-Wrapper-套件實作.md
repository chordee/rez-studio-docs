# Maya Wrapper 套件跨平台實作指南

本文檔提供 Autodesk Maya 在混合作業系統下的標準 Wrapper `package.py` 實作程式碼，支援 Windows 藝術家工作站與 Linux/Windows 算圖農場節點，並包含農場級的 `MAYA_APP_DIR` 環境隔離機制。

---

## 一、檔案存放位置

放置於中央網路儲存庫：

- `X:/rez-system/packages/maya/2024/package.py`（Linux: `/mnt/x/rez-system/packages/maya/2024/package.py`）
- `X:/rez-system/packages/maya/2027/package.py`（Linux: `/mnt/x/rez-system/packages/maya/2027/package.py`）

以下以 2024 為完整範例；2027 使用相同內容，只需將 `version` 改為 `"2027"`。安裝路徑會由 `this.version` 動態組成。

---

## 二、完整 `package.py` 程式碼

```python
# -*- coding: utf-8 -*-
name = "maya"

version = "2024"

description = "Autodesk Maya DCC Wrapper Package (Default Installation)"

authors = ["Studio Pipeline Team"]

# Wrapper 僅為指標，禁止被本機快取系統複製
cachable = False

tools = [
    "maya",
    "mayapy",
    "mayabatch",
    "Render"
]

def commands():
    import os
    
    # 取得套件版本字串 (例如 "2024")
    ver_str = str(this.version)

    # 1. 依據作業系統解析官方預設安裝路徑
    if system.platform == "windows":
        maya_root = f"C:/Program Files/Autodesk/Maya{ver_str}"
    elif system.platform == "linux":
        maya_root = f"/usr/autodesk/maya{ver_str}"
    else:
        stop(f"不支援的作業系統架構: {system.platform}")

    # 2. 檢驗安裝實體是否存在
    if not os.path.exists(maya_root):
        stop(
            f"[Rez Wrapper] 找不到 Autodesk Maya 安裝目錄！\n"
            f"預期路徑: {maya_root}\n"
            f"請確認該機器是否已將 Maya 安裝在官方預設路徑。"
        )

    # 3. 核心環境變數配置
    env.MAYA_LOCATION = maya_root
    
    # 將 Maya 的二進位執行檔目錄置頂 (包含 maya, mayapy, Render 以及 Windows 的 mayabatch.exe)
    env.PATH.prepend(f"{maya_root}/bin")

    # 4. 條件式農場隔離策略：僅在算圖節點重定向 MAYA_APP_DIR 與 MAYA_ENV_DIR
    # - 美術工作站：維持預設（Windows: ~/Documents/maya；Linux: ~/maya），保留個人偏好與 Shelf
    # - 算圖農場：導向部署時預建、僅 Worker 可寫入的目錄（見 02 第二節），
    #   避免家目錄中的 Maya.env、modules/、scripts/ 與 plug-ins/ 被帶入農場
    if defined("STUDIO_FARM_NODE") and getenv("STUDIO_FARM_NODE") == "1":
        prefs_root = "/var/cache/farm-prefs" if system.platform == "linux" else "C:/farm-prefs"
        maya_app_dir = f"{prefs_root}/maya"
        if not os.path.isdir(maya_app_dir):
            stop(
                f"[Rez Wrapper] 找不到 Maya 農場偏好目錄！\n"
                f"預期路徑: {maya_app_dir}\n"
                f"請依部署規範預建目錄並授權 Worker 寫入（見 02 第二節）。"
            )
        env.MAYA_APP_DIR = maya_app_dir
        env.MAYA_ENV_DIR = maya_app_dir
```

---

## 三、環境變數與架構設計說明

1. **`MAYA_LOCATION` 的權威性**：
   Autodesk 原生工具、算圖指令 `Render` 與 Python 直譯器 `mayapy` 均高度依賴 `MAYA_LOCATION`。`mayapy` 啟動時會自動解析並組裝內部的 Python 環境，**無須手動將 Maya 內嵌 Python 加入全域 `PYTHONPATH`**，確保環境隔離。
2. **`Render` 算圖入口支援**：
   `Render` 是 Deadline 等農場派遣系統啟動 Maya 算圖任務的標準 CLI 入口。透過 `env.PATH.prepend("{maya_root}/bin")`，農場還原環境後可直接觸發 `Render`。
3. **`mayabatch` 與 Linux 差異**：
   `mayabatch.exe` 在 Windows 上原生位於 `{maya_root}/bin` 目錄下，因為該目錄已加入 `PATH`，可直接呼叫，**無須設置多餘的 `alias()`**（避免遇到 Windows cmd 下 doskey 的批次失效問題）。在 Linux 上執行無介面批次作業時，標準呼叫方式為 `maya -batch`。
4. **移除 Linux `LD_LIBRARY_PATH` 與空字串初始化**：
   - Maya 本身依賴自身的 RPATH 讀取庫檔，不應全域 prepend `LD_LIBRARY_PATH`。
   - 諸如 `MAYA_MODULE_PATH` 等變數無需在 Wrapper 中預先初始化為空字串，外掛套件（如 Maya-USD）在首次 `append()` 時即可正確建立變數。
5. **Maya 農場偏好與 `Maya.env` 隔離**：
   僅在 `STUDIO_FARM_NODE=1` 時，將 `MAYA_APP_DIR` 與 `MAYA_ENV_DIR` 同時指向 `C:/farm-prefs/maya` 或 `/var/cache/farm-prefs/maya`。依 [Autodesk 的搜尋順序](https://help.autodesk.com/cloudhelp/2024/ENU/Maya-EnvVar/files/GUID-8EFB1AC1-ED7D-4099-9EEE-624097872C04.htm)，Maya 優先讀取 `MAYA_ENV_DIR` 下的 `Maya.env`。若只改 `MAYA_APP_DIR`，Worker 仍可能讀到父行程指定的個人設定。此範例讓同一節點的 Maya 版本共用農場根目錄下的 `maya/Maya.env`。
   - **部署時預建目錄**：目前僅在 Windows 上以 Maya 2027 的 `mayapy` 實測過：父目錄可寫入時，Maya 會自行建立 `MAYA_APP_DIR`；Linux、GUI 與 `Render` 尚未驗證。為了讓部署端統一控管權限，仍依 [02 第二節](02-客戶端與算圖農場部署.md) 預建 `maya/` 並授權 Worker。目錄缺失時由 Wrapper 呼叫 `stop()` 中止。
   - **邊界與限制**：`MAYA_APP_DIR` 只隔離使用者家目錄層級，**無法**取代系統共享模組的清理（`Common Files/.../mayausd.mod` 仍須依 [03](03-DCC-Wrapper-規範與預設路徑.md) 與 [10](10-Maya-USD外掛套件實作.md) 停用或移除）。同節點上各任務會共用這個目錄，需要逐任務隔離時由派送端另行處理；Windows／Linux 農場實機隔離行為尚待實測驗證。

---

## 四、驗證測試指令

### 1. `mayapy` 無介面測試
在終端機執行 standalone 啟動指令：

```bash
rez-env maya==2024 -- mayapy -c "import maya.standalone; maya.standalone.initialize(); import maya.cmds as cmds; print('Maya Version:', cmds.about(v=True))"
```

預期輸出：
```text
Maya Version: 2024
```

第二個版本使用相同方式驗證：

```bash
rez-env maya==2027 -- mayapy -c "import maya.standalone; maya.standalone.initialize(); import maya.cmds as cmds; print('Maya Version:', cmds.about(v=True))"
```

預期輸出：

```text
Maya Version: 2027
```

### 2. 農場渲染指令測試
驗證 `Render` 指令是否正確綁定：

```bash
rez-env maya==2024 -- Render -help
```

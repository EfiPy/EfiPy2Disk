# EfiPy2

EfiPy2 is a Python wrapper for UEFI/EFI and low-level hardware platform structures.

EfiPy2 是一個針對 UEFI/EFI 與底層硬體平台結構所設計的 Python 封裝函式庫。

## EfiPy2 Library / 函式庫路徑

* `Efi\StdLib\lib\python36.8\site-packages\EfiPy2`

## EfiPy2 Sample / 範例程式路徑

* `Efi\Apps\EfiPy2Sample`

## EfiPy Information / 相關資訊

* GitHub: https://github.com/EfiPy/EfiPy2
* Blog: https://efipy.blogspot.com/
* X (Twitter): https://x.com/EfiPy
* Contact: EfiPy.core@gmail.com

## Git Clone & Submodules / 複製專案與子模組

Clone this repository along with all submodules using `--recursive`:

請加上 `--recursive` 參數以一併下載本專案及所有子模組：

```bash
# SSH
git clone --recursive git@github.com:EfiPy/EfiPy2Disk.git

# HTTPS
git clone --recursive https://github.com/EfiPy/EfiPy2Disk.git
```

If you have already cloned the repository without submodules, initialize and update them with:

如果已先 clone 專案但尚未下載子模組，可執行以下指令進行初始化與更新：

```bash
git submodule update --init --recursive
```

### Submodules List / 子模組列表

| Path / 路徑 | Repository URL / 專案網址 | Branch / 分支 |
| --- | --- | --- |
| `Efi/Apps` | `git@github.com:EfiPy/EfiPy2Apps.git` | - |
| `Efi/Apps/SimpleFileRemoteCopy` *(nested / 巢狀)* | `git@github.com:EfiPy/SimpleFileRemoteCopy.git` | - |
| `Efi/StdLib/lib/python36.8/site-packages/pciids` | `git@github.com:EfiPy/pciids.py.git` | `main` |
| `Efi/StdLib/lib/python36.8/site-packages/pciids/pciids` *(nested / 巢狀)* | `https://github.com/pciutils/pciids.git` | - |

## Install on UEFI Shell Disk / 安裝至 UEFI Shell 磁碟

### Installation Steps / 安裝步驟

1. **Prepare a FAT32 disk / 準備 FAT32 磁碟**

   Format a USB flash drive (or virtual disk image such as QEMU/OVMF) as **FAT32**.

   將 USB 隨身碟（或 QEMU/OVMF 等虛擬磁碟映像檔）格式化為 **FAT32**。

2. **Copy the `Efi` directory / 複製 `Efi` 目錄**

   Copy the entire `Efi` folder from `EfiPyDisk` to the root directory of the FAT32 disk (you may exclude `.git` directories if copying manually). The disk root should contain:

   將 `EfiPyDisk` 中的整個 `Efi` 資料夾複製到 FAT32 磁碟根目錄（手動複製時可略過 `.git` 目錄），磁碟根目錄結構如下：

   ```text
   <FAT32 Disk Root>/
   └── Efi/
       ├── BOOT/      # UEFI Shell (BOOTX64.EFI)
       ├── Tools/     # Python.efi, shutdown.nsh
       ├── StdLib/    # Python 3.6.8 standard library, etc/, and site-packages (EfiPy2, corepy, pAnalyzer, pciids)
       └── Apps/      # Sample scripts (EfiPy2Sample, AcpiApps, PciApps, SmbiosApps, etc.)
   ```

3. **Boot into UEFI Shell / 進入 UEFI Shell**

   Disable **Secure Boot** in BIOS/UEFI settings (or sign the `.efi` binaries with your own enrolled keys), then boot from the USB drive (via `Efi\BOOT\BOOTX64.EFI`) or enter the firmware's built-in UEFI Shell.

   請先在 BIOS/UEFI 設定中關閉 **Secure Boot**（或自行對 `.efi` 檔案簽章並匯入金鑰），接著從該 USB 磁碟開機（透過 `Efi\BOOT\BOOTX64.EFI`）或進入主機板內建的 UEFI Shell。

4. **Run EfiPy2 in UEFI Shell / 在 UEFI Shell 中執行 EfiPy2**

   Switch to the FAT32 filesystem (for example, `fs0:`) and run `Python.efi` with a sample script:

   切換至對應的 FAT32 檔案系統（例如 `fs0:`），即可透過 `Python.efi` 執行範例程式：

   ```shell
   fs0:
   Efi\Tools\Python.efi Efi\Apps\EfiPy2Sample\EfiPy2ProtocolSample1.py
   ```

### Additional Files Check / 需自行確認或額外安裝的 `.efi` 與檔案

The `EfiPyDisk` directory already bundles X64 `BOOTX64.EFI`, X64 `Python.efi`, `Efi\StdLib\etc\*`, and Python 3.6.8 standard libraries. Depending on your target platform or workflow, check whether you need to prepare the following files separately:

`EfiPyDisk` 目前已包含 X64 版的 `BOOTX64.EFI`、`Python.efi`、`Efi\StdLib\etc\*` 及 Python 3.6.8 標準函式庫。請依目標平台與使用情境，確認是否需要自行準備以下檔案：

| File / 檔案 | Target Path / 目標路徑 | Status & Notes / 狀態與說明 |
| --- | --- | --- |
| `Python.efi` | `Efi\Tools\Python.efi` | **Must be a Python 3.6.8 EFI executable built with EfiPy2 extensions** (`LibEfiPy2`, `LibPythonCtypes`, `LibCorePy`); standard upstream `edk2-libc` `Python.efi` will not work. X64 binary is included in local disk; if missing or targeting another architecture, build `Python368.inf` from `EfiPy/edk2` (`edk2-stable202305-EfiPy2`) + `EfiPy/edk2-libc` (`v3.6.8.2-EfiPy2`) and copy it here.<br>**必須是包含 EfiPy2 擴充模組（`LibEfiPy2`、`LibPythonCtypes`、`LibCorePy`）的 Python 3.6.8 EFI 執行檔**，一般官方原版 `edk2-libc` 編譯的 `Python.efi` 無法使用。本機已包含 X64 版本；若缺少此檔或需用於其他架構，請由 `EfiPy/edk2`（`edk2-stable202305-EfiPy2`）與 `EfiPy/edk2-libc`（`v3.6.8.2-EfiPy2`）編譯 `Python368.inf` 後放入此目錄。 |
| `BOOTX64.EFI` *(or `BOOTAA64.EFI` / `BOOTIA32.EFI`)* | `Efi\BOOT\BOOT<ARCH>.EFI` | **No special EfiPy2 modification required** — any standard UEFI Shell compliant with **UEFI Shell Specification 2.0 / 2.2** (e.g., EDK2 `ShellPkg` from UDK2018 / `edk2-stable202305` or later) works, or you may use the firmware's built-in UEFI Shell. X64 `BOOTX64.EFI` is already included.<br>**無需 EfiPy2 特別客製化**，只要是符合 **UEFI Shell Specification 2.0 / 2.2**（例如 EDK2 `ShellPkg`，UDK2018 / `edk2-stable202305` 以上版本）的標準 UEFI Shell 程式即可，亦可直接使用主機板內建的 UEFI Shell。本機已包含 X64 版 `BOOTX64.EFI`。 |
| `startup.nsh` *(optional / 選用)* | `\startup.nsh` | Not included by default. You may create one at the disk root (e.g., to switch to `fs0:` or add `fs0:\Efi\Tools` to `PATH` automatically).<br>預設未提供；可視需求於磁碟根目錄自行建立（例如自動切換至 `fs0:` 或將 `fs0:\Efi\Tools` 加入 `PATH`）。 |
| `pAnalyze*.efi` *(optional / 選用)* | `Efi\Apps\pAnalyzerSample\` | X64 test binaries (`pAnalyzeApp.efi`, `pAnalyzeApp2.efi`, `pAnalyzeDrv.efi`, `pAnalyzeMultiDrv.efi`) are included. Rebuild from `pAnalyzerPkg` if targeting other architectures.<br>已包含 X64 測試檔；若用於其他架構需從 `pAnalyzerPkg` 重新編譯。 |

## Install in OS / 在作業系統中安裝

> [!NOTE]
> OS installation support is currently in the conceptual / planning stage.
>
> 在作業系統中安裝的功能目前仍在構想與規劃階段。

Since EfiPy2 interacts with low-level hardware platform structures, administrator/root privileges are recommended when installing EfiPy2.

由於 EfiPy2 涉及底層硬體平台結構的操作，建議使用系統管理員或 root 權限進行安裝。

### Linux

Run the installation script to copy the library into `Src` and install it via `pip`:

執行安裝腳本，將函式庫複製至 `Src` 目錄並透過 `pip` 安裝：

```bash
chmod 755 install.sh
./install.sh
```

### Windows

Run the batch script in an elevated Command Prompt (Run as Administrator):

請以系統管理員身分開啟命令提示字元並執行批次檔：

```bat
install.bat
```

## Build Packages / 建置套件

### Build Python Package / 建置 Python 套件

Use `build.sh` (Linux) or `build.bat` (Windows) to prepare the `Src` directory and build the Python distribution package:

可使用 `build.sh`（Linux）或 `build.bat`（Windows）自動準備 `Src` 目錄並建置 Python 套件：

```bash
# Linux
./build.sh
```

```bat
:: Windows
build.bat
```

### Build Debian (.deb) Package / 建置 Debian (.deb) 套件

Before building the `.deb` package, make sure the `Src/EfiPy2` directory has been prepared (for example, by running `./install.sh` or `./build.sh` first, or copying `Efi/StdLib/lib/python36.8/site-packages/EfiPy2` into `Src/`).

建置 `.deb` 套件前，請先確認已準備好 `Src/EfiPy2` 目錄（例如先執行過 `./install.sh` 或 `./build.sh`，或手動將 `Efi/StdLib/lib/python36.8/site-packages/EfiPy2` 複製到 `Src/`）。

Then install the required build tools and run `setup.py` (or `./build_deb.sh`):

接著安裝相依建置工具並執行 `setup.py`（或直接執行 `./build_deb.sh`）：

```bash
sudo apt install fakeroot python3-stdeb dh-python
python3 setup.py --command-packages=stdeb.command bdist_deb
```

## Copyright & License / 版權與授權

Copyright (C) 2015 - 2026 MaxWu (`efipy.core@gmail.com`).

EfiPy / EfiPy2 is licensed under **GPL-2.0**. Third-party components and submodules (such as EDK II, Python 3.6.8 standard library, `pciids`, and `corepy`) remain subject to their respective licenses.

版權所有 (C) 2015 - 2026 MaxWu（`efipy.core@gmail.com`）。

EfiPy / EfiPy2 採用 **GPL-2.0** 授權條款；其餘第三方元件與子模組（例如 EDK II、Python 3.6.8 標準函式庫、`pciids`、`corepy` 等）則分別適用各自原有的授權條款。

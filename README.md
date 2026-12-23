# pyesxi

把 Dell 伺服器 iDRAC 上的硬體資訊（CPU、記憶體、硬碟、網卡、電源、感測器等）一次抓下來，回傳成 Python dict 的小套件。

- **一行取得整台機器的硬體清單**：呼叫 `dellemc_get_system_inventory()`，透過 iDRAC 回傳 BIOS、CPU、RAID 卡、硬碟、記憶體、網卡、電源、感測器等 20 多類資料。
- **racadm + Redfish 精簡版**：`DellEMC` 類別用 SSH 下 `racadm` 指令，搭配 Redfish API，整理出 CMDB 用得到的欄位（序號、型號、總核心數、總容量等）。
- **給資產系統用**：這是我在 [XCMDB](https://github.com/Maliaotw/XCMDB) 裡採集實體機資料用的元件。

技術：Python 3.6+、Dell OpenManage Python SDK（omsdk）、Ansible 2.9 的 Dell EMC iDRAC 模組、paramiko、requests。

---

## 快速開始

已發佈到 PyPI（目前是 0.0.3 版）：

```bash
pip install pyesxi
# omsdk 沒有放在 PyPI，要另外裝 repo 裡附的 wheel
pip install https://github.com/Maliaotw/pyesxi/raw/main/omsdk-1.2.445-py2.py3-none-any.whl
```

### 取得完整硬體清單

```python
from pyesxi import dellemc_get_system_inventory

inventory = dellemc_get_system_inventory(
    idrac_ip="iDRAC 的 IP",
    idrac_port=443,
    idrac_user="帳號",
    idrac_passwd="密碼",
)
```

回傳的是 iDRAC 的 `SystemInventory`，每個分類是一個 list，例如：

```python
{
    "SystemInventory": {
        "BIOS": [{"VersionString": "1.2.11", ...}],
        "CPU": [{"Model": "Intel(R) Xeon(R) Gold 5118 CPU @ 2.30GHz", "NumberOfEnabledCores": "12", ...}, ...],
        "Memory": [{"Size": "32.0 GB", "MemoryType": "DDR4", ...}, ...],
        "PhysicalDisk": [{"Size": "278.88", "MediaType": "HDD", ...}, ...],
        ...
    }
}
```

包含的分類：BIOS、CPU、Controller、Enclosure、License、Memory、NIC、PCIDevice、PhysicalDisk、PowerSupply、Sensors_Amperage、Sensors_Battery、Sensors_Intrusion、Sensors_Temperature、Sensors_Voltage、Subsystem、System、SystemBoardMetrics、SystemMetrics、Video、iDRAC、iDRACNIC。

### 只要 CMDB 常用欄位

```python
from pyesxi.dellemc import DellEMC

dell = DellEMC(ip="iDRAC 的 IP", user="帳號", passwd="密碼")
data = dell.run()   # {'basic': {...}, 'cpu': [...], 'mem': [...], 'disk': [...], 'nic': [...]}
dell.racadm.client.close()
```

`basic` 裡有作業系統、管理 IP、型號、廠牌、總記憶體、總核心數、總硬碟容量。

---

## 專案結構

```
pyesxi/
  dellemc_get_system_inventory.py   透過 omsdk / Ansible iDRAC 連線取得完整硬體清單
  dellemc.py                        DellEMC 類別：racadm（SSH）+ Redfish API 整理常用欄位
omsdk-1.2.445-py2.py3-none-any.whl  Dell OpenManage SDK（PyPI 上沒有，附在 repo）
setup.py / makefile                 打包與發佈到 PyPI
```

## 狀態

2021 年寫的版本，上面的範例輸出來自 Dell PowerEdge 14 代（iDRAC 9）。

- 綁定 `ansible==2.9.2`，新版 Ansible 已經把 Dell 模組移出核心，裝新版會 import 失敗。
- `DellEMC` 需要 `paramiko`，但 `setup.py` 沒有列進相依套件，要自己裝。
- 連線時不驗證 iDRAC 的 SSL 憑證（iDRAC 預設是自簽憑證）。

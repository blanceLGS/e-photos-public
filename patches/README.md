# 必需的 ESP-IDF 补丁

## esp32p4-eco7-dcdc-settle.patch

**现象**：P4 ECO7（v3.x）每次上电/复位，第一次启动都在 `bootloader_init()` 内卡死约 0.9 s，被 ROM 的 flashboot MWDT 复位（`rst:0x7 HP_SYS_HP_WDT_RESET`）后第二次才正常启动；偶发 `Instruction access fault` panic。公开问题：espressif/esp-idf#19323。

**根因**：`rtc_clk_init()` 从 HP LDO 切到 DCDC 时，清掉 `PMU_DCDC_FB_RES_FORCE_PD` 后只等 **10 µs** 就关掉 HP LDO。本板 DCDC 输出还没建立，VDD_HP 跌落，CPU 取指失败 → 卡死。

**实测**（RTS 复位，同一固件，仅改这一处延时）：

| 延时 | 首次启动成功 |
| --- | --- |
| 10 µs（上游默认） | 0/8 |
| 5 ms | 16/16 |

**打补丁**（IDF 升级/重装后需重打）：

```powershell
cd D:\APP\ESP-IDF\v5.5.4\.espressif\v5.5.4\esp-idf
git apply <repo>\patches\esp32p4-eco7-dcdc-settle.patch
```

应用后 IDF 会显示为 `v5.5.4-dirty`，属正常现象。

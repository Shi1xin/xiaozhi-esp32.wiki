# X-Atom 固件操作指南

## 烧录

下载 [linx-v2.5.3-xatom](https://github.com/Shi1xin/xiaozhi-esp32/releases/tag/linx-v2.5.3-xatom) 的 `xatom-linx-2.5.3-merged.bin`：

```
esptool.py write_flash 0x0 xatom-linx-2.5.3-merged.bin
```

## 配网（BluFi）

1. 无凭据时开机自动进入配网；已有凭据时长按按键 3 秒进入配网（播报「配网模式」）。
2. 手机打开 Linx App，扫描到 `ESP_<12位MAC>` 设备后按 App 流程选 Wi-Fi、填密码。
## 按键

| 操作 | 行为 |
| --- | --- |
| 单击 | 进入/结束对话 |
| 双击 | 重启 |
| 三击 | 切换 Wi-Fi ↔ 4G（自动重启生效） |
| 长按 3 秒 | 进入 BluFi 配网；4G 模式下为救援（重启后强制 Wi-Fi 配网） |
| 长按 7 秒 | 关机 |
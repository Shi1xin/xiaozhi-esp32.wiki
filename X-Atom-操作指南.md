# X-Atom 固件操作指南

## 烧录

下载 [linx-v2.5.3-xatom](https://github.com/Shi1xin/xiaozhi-esp32/releases/tag/linx-v2.5.3-xatom) 的 `xatom-linx-2.5.3-merged.bin`：

```
esptool.py write_flash 0x0 xatom-linx-2.5.3-merged.bin
```

或用 ESP-Launchpad DIY 模式，偏移填 `0x0`。

## 配网（BluFi）

1. 无凭据时开机自动进入配网；已有凭据时长按按键 3 秒进入配网（播报「配网模式」）。
2. 手机打开 Linx App，扫描到 `ESP_<12位MAC>` 设备后按 App 流程选 Wi-Fi、填密码。
3. 设备连上 Wi-Fi 后自动激活（需先在灵矽平台完成绑定）。

## 按键

| 操作 | 行为 |
| --- | --- |
| 单击 | 进入/结束对话 |
| 双击 | 重启 |
| 三击 | 切换 Wi-Fi ↔ 4G（自动重启生效） |
| 长按 3 秒 | 进入 BluFi 配网；4G 模式下为救援（重启后强制 Wi-Fi 配网） |
| 长按 7 秒 | 关机 |

## 日常使用

- 唤醒词：「你好小智」
- 配网成功 / 激活完成有提示音；进入配网播报「配网模式」
- 关机 = 长按 7 秒；重启 = 双击；也可由 App/服务端远程下发 `self.reboot` / `self.xatom.shutdown`
- 雷达检测到人活动会自动唤醒（每 1 秒至多一次）

## 恢复原厂固件

刷写前如备份过整片 16MB flash，整片写回即可：

```
esptool.py write_flash 0x0 <原厂备份.bin>
```

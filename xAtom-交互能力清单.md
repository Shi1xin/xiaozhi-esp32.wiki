# xAtom 交互能力清单

固件可调用的全部操作（函数/动作）分类枚举。交互设计时把任意输入手势映射到这些调用项即可。当前按键映射见 [[xAtom-操作指南]]。

## 对话与语音

| 调用 | 行为 |
| --- | --- |
| `ToggleChatState()` | 唤醒进入对话；对话中调用则打断/结束 |
| `StartListening()` / `StopListening()` | 强制进入 / 退出聆听 |
| `AbortSpeaking(reason)` | 打断当前播报（按键打断、远端打断、新指令等） |
| `ResetProtocol()` | 断开并重置协议通道（进入配网前调用） |
| `WakeWordInvoke(word)` | 以指定唤醒词触发唤醒 |
| `EnableWakeWordDetection(bool)` | 唤醒词检测开关 |
| `EnableAudioTesting(bool)` | 音频自测环回 |
| `EnableDeviceAec(bool)` / `SetAecMode(mode)` | 设备侧 AEC 开关 / 模式 |
| `IsVoiceDetected()` | 语音活动查询 |
| `PlaySound(OGG_*)` | 播放提示音：WIFICONFIG、SUCCESS、ACTIVATION、LOW_BATTERY、EXCLAMATION、POPUP、VIBRATION、UPGRADE、WELCOME、0–9 数字音 |
| `Alert(status, message, emotion, sound)` | 状态显示 + 播报组合（无屏板上即纯播报） |
| `DismissAlert()` | 清除 alert |
| `StartNotification(url, subtitles)` / `StopNotification()` | 通知播报启停 |

## 音频输入/输出通道

| 调用 | 行为 |
| --- | --- |
| `codec->SetOutputVolume(0-100)` | 音量 |
| `codec->EnableOutput(bool)` | 功放开关（输出静音） |
| `codec->EnableInput(bool)` | 麦克风通道开关（采集静音） |
| `codec->SetInputGain(float)` | 麦克风增益 |

## 网络与配网

| 调用 | 行为 |
| --- | --- |
| `EnterWifiConfigMode()` | 进入 BluFi 配网：广播开 + 播报 |
| `Blufi::GetInstance().deinit()` | 关闭 BLE 配网资源 |
| `QueueAction(kActionSwitchToWifi/kActionSwitchTo4g)` | 切网：写 `network.type` 后重启 |
| `QueueAction(kActionWifiConfig)` | 队列进入配网（保留凭据） |
| `QueueAction(kActionRescueWifi)` | 4G 救援：写 `network.type=0` + `xatom.provision` 后重启，强制 Wi-Fi 配网 |
| `SetPowerSaveLevel(level)` | 功耗档：PERFORMANCE / BALANCED / LOW_POWER（Wi-Fi 省电 + 4G 模组 sleepmode） |

## 系统

| 调用 | 行为 |
| --- | --- |
| `Application::Reboot()` | 重启 |
| `DoShutdown()` | 关机序列：PA 关 → 灯灭 → GPIO39 低 → AXP2101 断电 |
| `UpgradeFirmware(url[, version])` | OTA 升级 |
| `SetDeviceState(state)` | 状态机切换（starting / wifi_configuring / activating / idle / connecting / listening / speaking / notifying / fatal_error） |
| `SendMcpMessage(payload)` | 向 App/服务端发 MCP 消息 |
| `RequestActivity()` | 重置空闲/功耗计时（防休眠） |
| `CanEnterSleepMode()` | 休眠准入查询 |

## MCP 远端工具（App/服务端调用）

| 工具 | 行为 |
| --- | --- |
| `self.reboot` | 重启 |
| `self.xatom.shutdown` | 延迟 1s 执行关机序列 |
| `self.xatom.switch_network` | 参数 `wifi`/`4g`，切网重启 |
| `self.xatom.get_state` | 读电源/IMU/雷达/按键快照 JSON |
| `self.audio_speaker.set_volume` | 音量 |
| `self.upgrade_firmware` | OTA |
| `self.get_device_status` | 电量/网络/固件状态 |
| `self.get_system_info` | 内存/芯片信息 |
| `self.assets.set_download_url` | 资源包下载地址 |

## 灯环（4 像素 WS2812，`CircularStrip`）

| 调用 | 行为 |
| --- | --- |
| `SetAllColor({r,g,b})` | 整环颜色 |
| `SetBrightness(default, low)` | 高/低两档亮度 |
| `Blink(color, interval_ms)` | 闪烁 |
| `Breathe(low, high, interval_ms)` | 呼吸 |
| 逐像素 RGB | 4 颗各自 24-bit 颜色，可组合分区/旋转/进度/追逐/彩虹等任意模式 |

## 可作触发的输入事件

| 可定义事件 | 触发源 | 状态 |
| --- | --- | --- |
| 单击 / 双击 / N 击 / 长按任意多个阈值 / 按下 / 松开 / 持续按住 / 开机按住 | 按键 GPIO5 | 已实现全部注册能力 |
| 有人/活动遥测帧、GPIO16 电平、限频唤醒 | RKB1161 毫米波雷达 | 唤醒已实现，其余可扩展 |
| 摇/拍/翻/跌落 | QMI8658 六轴加速度/角速度传感器（IRQ 脚已接） | 可定义 |
| 插电/拔电、充电中/充满、低电、芯片温度、PEK 电源键 IRQ | AXP2101 电源管理芯片 | 轮询可读，可定义播报/灯效 |
| 手机连接/断开（配网期内） | BLE | 可定义 |
| 连接、断开、漫游、注册、信号档 | Wi-Fi / 4G | 事件回调已存在 |
| 唤醒词、VAD 语音活动 | 麦克风 | 已实现 |

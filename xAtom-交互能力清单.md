## 对话与语音

| 行为 | 调用 |
| --- | --- |
| 唤醒进入对话；对话中调用则打断/结束 | `ToggleChatState()` |
| 强制进入 / 退出聆听 | `StartListening()` / `StopListening()` |
| 打断当前播报（按键打断、远端打断、新指令等） | `AbortSpeaking(reason)` |
| 断开并重置协议通道（进入配网前调用） | `ResetProtocol()` |
| 以指定唤醒词触发唤醒 | `WakeWordInvoke(word)` |
| 唤醒词检测开关 | `EnableWakeWordDetection(bool)` |
| 音频自测环回 | `EnableAudioTesting(bool)` |
| 设备侧 AEC 开关 / 模式 | `EnableDeviceAec(bool)` / `SetAecMode(mode)` |
| 语音活动查询 | `IsVoiceDetected()` |
| 播放提示音：WIFICONFIG、SUCCESS、ACTIVATION、LOW_BATTERY、EXCLAMATION、POPUP、VIBRATION、UPGRADE、WELCOME、0–9 数字音 | `PlaySound(OGG_*)` |
| 状态显示 + 播报组合（无屏板上即纯播报） | `Alert(status, message, emotion, sound)` |
| 清除 alert | `DismissAlert()` |
| 通知播报启停 | `StartNotification(url, subtitles)` / `StopNotification()` |

## 音频输入/输出通道

| 行为 | 调用 |
| --- | --- |
| 音量 | `codec->SetOutputVolume(0-100)` |
| 功放开关（输出静音） | `codec->EnableOutput(bool)` |
| 麦克风通道开关（采集静音） | `codec->EnableInput(bool)` |
| 麦克风增益 | `codec->SetInputGain(float)` |

## 网络与配网

| 行为 | 调用 |
| --- | --- |
| 进入 BluFi 配网：广播开 + 播报 | `EnterWifiConfigMode()` |
| 关闭 BLE 配网资源 | `Blufi::GetInstance().deinit()` |
| 切网：写 `network.type` 后重启 | `QueueAction(kActionSwitchToWifi/kActionSwitchTo4g)` |
| 队列进入配网（保留凭据） | `QueueAction(kActionWifiConfig)` |
| 4G 救援：写 `network.type=0` + `xatom.provision` 后重启，强制 Wi-Fi 配网 | `QueueAction(kActionRescueWifi)` |
| 功耗档：PERFORMANCE / BALANCED / LOW_POWER（Wi-Fi 省电 + 4G 模组 sleepmode） | `SetPowerSaveLevel(level)` |

## 系统

| 行为 | 调用 |
| --- | --- |
| 重启 | `Application::Reboot()` |
| 关机序列：PA 关 → 灯灭 → GPIO39 低 → AXP2101 断电 | `DoShutdown()` |
| OTA 升级 | `UpgradeFirmware(url[, version])` |
| 状态机切换（starting / wifi_configuring / activating / idle / connecting / listening / speaking / notifying / fatal_error） | `SetDeviceState(state)` |
| 向 App/服务端发 MCP 消息 | `SendMcpMessage(payload)` |
| 重置空闲/功耗计时（防休眠） | `RequestActivity()` |
| 休眠准入查询 | `CanEnterSleepMode()` |

## MCP 远端工具（App/服务端调用）

| 行为 | 工具 |
| --- | --- |
| 重启 | `self.reboot` |
| 延迟 1s 执行关机序列 | `self.xatom.shutdown` |
| 参数 `wifi`/`4g`，切网重启 | `self.xatom.switch_network` |
| 读电源/IMU/雷达/按键快照 JSON | `self.xatom.get_state` |
| 音量 | `self.audio_speaker.set_volume` |
| OTA | `self.upgrade_firmware` |
| 电量/网络/固件状态 | `self.get_device_status` |
| 内存/芯片信息 | `self.get_system_info` |
| 资源包下载地址 | `self.assets.set_download_url` |

## 灯环（4 像素 WS2812，`CircularStrip`）

| 行为 | 调用 |
| --- | --- |
| 整环颜色 | `SetAllColor({r,g,b})` |
| 高/低两档亮度 | `SetBrightness(default, low)` |
| 闪烁 | `Blink(color, interval_ms)` |
| 呼吸 | `Breathe(low, high, interval_ms)` |
| 逐像素 RGB：4 颗各自 24-bit 颜色，可组合分区/旋转/进度/追逐/彩虹等任意模式 | `SetAllColor` / 底层 strip 驱动 |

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

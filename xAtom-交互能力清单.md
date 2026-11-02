## 对话与语音

| 行为 | 调用 |
| --- | --- |
| 唤醒进入对话；对话中调用则打断/结束 | `ToggleChatState()` |
| 强制进入 / 退出聆听 | `StartListening()` / `StopListening()` |
| 打断当前播报 | `AbortSpeaking(reason)` |
| 断开并重置协议通道 | `ResetProtocol()` |
| 注入唤醒词触发唤醒 | `WakeWordInvoke(word)` |
| 唤醒词检测开关 | `EnableWakeWordDetection(bool)` |
| 音频自测（录-放环回） | `EnableAudioTesting(bool)` |
| 设备侧 AEC 开关 / 模式 | `EnableDeviceAec(bool)` / `SetAecMode(mode)` |
| 语音活动查询 | `IsVoiceDetected()` |
| 播放内置提示音 | `PlaySound(OGG_*)` |
| 状态播报组合 | `Alert(status, message, emotion, sound)` |
| 清除 alert | `DismissAlert()` |
| 通知播报启停 | `StartNotification(url, subtitles)` / `StopNotification()` |

<details><summary>完整定义</summary>

**`ToggleChatState()`** — 按当前状态分派：
- idle → 打开音频通道并进入 listening（通道未开时先经 connecting，置功耗 PERFORMANCE 后连接）
- speaking → 打断播报（`AbortSpeaking`）
- listening → 关闭音频通道，回 idle
- notifying → 停止通知播报，回 idle
- activating → 取消激活流程，回 idle
- wifi_configuring ↔ audio_testing 互切（配网期内切到自测）
- 线程安全：只置事件位，实际分派在主循环；可在按键等任意上下文调用

**`StartListening()` / `StopListening()`** — 与 ToggleChatState 同族但模式固定为 manual-stop：
- Start：idle 开通道进聆听；speaking 先打断再聆听；notifying 停通知
- Stop：listening 时发 `SendStopListening` 并回 idle；audio_testing 退出回配网态；notifying 停通知
- 其余状态为空操作

**`AbortSpeaking(reason)`** — 置 aborted 标志并向服务端发送打断原因（none / wake_word_detected / 等）。停止播放本身由后续状态切换清空解码队列完成

**`ResetProtocol()`** — 主任务内执行：停通知、关闭音频通道、销毁协议对象。配网前调用；之后重新激活/连接时重建协议。期间设备不在线

**`WakeWordInvoke(word)`** — 与物理唤醒词同路径：
- idle / notifying → 停通知后开通道、上报唤醒词、进入 listening
- speaking → 打断
- listening → 关闭通道
- 可在任意线程调用（内部 Schedule）

**`EnableWakeWordDetection(bool)`** — 开关 WakeNet 唤醒引擎。开启时惰性初始化音频引擎并重置输入重采样器；无唤醒词模型时自动回落到关。speaking/配网态下固件会自动管理此开关

**`EnableAudioTesting(bool)`** — 自测环回：开启后麦克风编码包不进发送队列，进入本地 testing 队列；关闭时该队列整体换入解码队列播放——效果是"录一段、回放一段"。配网状态下用 ToggleChatState 进入

**`EnableDeviceAec(bool)`** — 开关 AFE 回声消除；引擎未初始化时挂起，初始化后自动生效

**`SetAecMode(mode)`** — 三档：`kAecOff`（关闭设备 AEC，聆听默认 auto-stop 模式）、`kAecOnServerSide`（交给服务端）、`kAecOnDeviceSide`（本端）。切换会关闭已开的音频通道，下次对话按新模式重连。xAtom 默认设备端（ES8311 有参考通道）

**`IsVoiceDetected()`** — VAD 当前是否检测到语音的查询标志，聆听态内更新

**`PlaySound(OGG_*)`** — 解码内置 OGG 资源推入播放队列；输出关闭时自动打开功放并在播完后由功耗检查定时器回收。可用音源：`OGG_WIFICONFIG`、`OGG_SUCCESS`、`OGG_ACTIVATION`、`OGG_LOW_BATTERY`、`OGG_EXCLAMATION`、`OGG_POPUP`、`OGG_VIBRATION`、`OGG_UPGRADE`、`OGG_WELCOME`、`OGG_0`–`OGG_9`。优先级低于 ResetDecoder——状态切换清队列会截断未播完的部分

**`Alert(status, message, emotion, sound)`** — 显示状态/情绪/消息 + 播报。xAtom 无屏，等效于"记日志 + 播 sound"；sound 为空则静默

**`DismissAlert()`** — 清除 last_error 并把显示回 idle 默认；xAtom 上仅清错误缓存

**`StartNotification(url, subtitles)` / `StopNotification()`** — 服务端推送的通知播放：仅 idle 且非忙时受理；置 PERFORMANCE、关语音处理、释放唤醒词资源、进 notifying 态播放 url 音频流；Stop 复位解码、功耗回 LOW_POWER、回 idle。可被按键/唤醒词打断

</details>

## 音频输入/输出通道

| 行为 | 调用 |
| --- | --- |
| 音量 | `codec->SetOutputVolume(0-100)` |
| 功放开关（输出静音） | `codec->EnableOutput(bool)` |
| 麦克风通道开关 | `codec->EnableInput(bool)` |
| 麦克风增益 | `codec->SetInputGain(float)` |

<details><summary>完整定义</summary>

**`SetOutputVolume(0-100)`** — 软件音量，写入 codec 并持久化到 NVS `audio.output_volume`；重启保留。PlaySound 和 TTS 共用一个音量

**`EnableOutput(bool)`** — 输出通道总开关。xAtom 上 PA 引脚跟随 output_enabled：关=功放断电+无输出。PlaySound/播报会自动重新打开

**`EnableInput(bool)`** — 采集通道开关；关闭后上行音频停止（等同硬件层静音），不影响唤醒检测已建立的引擎资源

**`SetInputGain(float)`** — 麦克风增益系数，运行态生效，不持久化

</details>

## 网络与配网

| 行为 | 调用 |
| --- | --- |
| 进入 BluFi 配网 | `EnterWifiConfigMode()` |
| 关闭 BLE 配网资源 | `Blufi::GetInstance().deinit()` |
| 切换网络并重启 | `QueueAction(kActionSwitchToWifi/kActionSwitchTo4g)` |
| 队列进入配网（保留凭据） | `QueueAction(kActionWifiConfig)` |
| 4G 救援：强制 Wi-Fi 配网 | `QueueAction(kActionRescueWifi)` |
| 功耗档切换 | `SetPowerSaveLevel(level)` |

<details><summary>完整定义</summary>

**`EnterWifiConfigMode()`** — 时序：发"进入配网"提示 → ResetProtocol 断连 → 延迟 1 秒（让播报收尾）→ 停 Wi-Fi 工作站 → `StartWifiConfigMode()`：状态置 wifi_configuring、灯环蓝闪、BluFi 广播 `ESP_<MAC>` 开、播"配网模式"音。已有凭据保留。在 starting/speaking/notifying/listening/idle 受理，其余状态拒绝

**`Blufi::GetInstance().deinit()`** — 注销 GATT、关广播、释放 BLE 内存。Wi-Fi Connected 事件已自动调用；手动调用用于提前回收蓝牙资源（之后若要再配网需重新 init）

**`QueueAction(kActionSwitchToWifi/kActionSwitchTo4g)`** — 1 秒防抖后经主任务执行：NVS `network.type` 写 0（Wi-Fi）/1（4G），立即重启。持久化，重启后按新网络启动。同一时间只允许一个 pending 动作，重复请求被拒绝

**`QueueAction(kActionWifiConfig)`** — 同上防抖，主任务内对当前 Wi-Fi 后端调 EnterWifiConfigMode。仅在 Wi-Fi 模式下有效

**`QueueAction(kActionRescueWifi)`** — NVS 写 `network.type=0` + `xatom.provision=true` 后重启；启动时消费该一次性标志：若无已存 SSID 走常规无凭据配网，若有 SSID 则显式进入 BluFi 配网。用于 4G 模式下回到 Wi-Fi 配网

**`SetPowerSaveLevel(level)`** — `PERFORMANCE` / `BALANCED` / `LOW_POWER`。Wi-Fi 模式由父类设 DTIM 省电；4G 模式向模组发 `AT+MLPMCFG="sleepmode"`（LOW→2，其余→0），经控制 worker 队列异步下发，失败不记账、连接事件会强制重发。自动行为：60 秒无活动 → PowerSaveTimer 置 LOW_POWER；按键/雷达/对话等活动 → PERFORMANCE

</details>

## 系统

| 行为 | 调用 |
| --- | --- |
| 重启 | `Application::Reboot()` |
| 关机（PMIC 断电） | `DoShutdown()` |
| OTA 升级 | `UpgradeFirmware(url[, version])` |
| 状态机切换 | `SetDeviceState(state)` |
| 向服务端发 MCP 消息 | `SendMcpMessage(payload)` |
| 重置空闲计时（防休眠） | `RequestActivity()` |
| 休眠准入查询 | `CanEnterSleepMode()` |

<details><summary>完整定义</summary>

**`Application::Reboot()`** — 停通知 → 关音频通道 → 销毁协议 → 停音频服务 → 延时 1 秒 → `esp_restart()`。NVS（凭据、音量、network.type）全部保留。执行期间占用主任务约 1 秒

**`DoShutdown()`** — 关机序列（xAtom 板内）：codec 输出关（PA 断电）→ 灯环清零 → GPIO39 拉低 → AXP2101 寄存器 `0x10` 读改写置 bit0——PMIC 切断供电轨，整板断电。**不可由固件恢复**：此后按键失效，只能重新供电（插 USB/电池充电路径）启动

**`UpgradeFirmware(url[, version])`** — 停通知 → 关音频通道 → 播报 OTA 升级提示音 → 状态 upgrading（灯环绿快闪）→ 停音频服务 → HTTP 下载写入 OTA 分区。成功立即重启进新固件；失败恢复音频、报错并回到运行。需联网，url 为完整固件地址

**`SetDeviceState(state)`** — 经状态机做合法迁移，触发 `OnStateChanged`：灯环映射该状态灯效、按状态开关语音处理/唤醒检测/显示。可设值：starting / wifi_configuring / activating / idle / connecting / listening / speaking / notifying / upgrading / audio_testing / fatal_error。非法迁移被拒绝（返回 false）

**`SendMcpMessage(payload)`** — 主任务内经协议通道发送 MCP 消息，同时回调注册的广播监听。未连接时静默丢弃（protocol_ 为空则无操作）

**`RequestActivity()`** — 板级活动上报：1ms 定时器聚合多个请求 → `power_save_timer_->WakeUp()`（复位 60s 空闲倒计时、退出 LOW_POWER）+ 释放雷达唤醒锁存。纯防抖队列，不直接改状态

**`CanEnterSleepMode()`** — 三者同时成立才 true：状态 idle、音频通道已关、音频服务编解码/播放队列全空。供电源策略查询

</details>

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

<details><summary>完整定义</summary>

- `self.reboot`：同 `Application::Reboot()`，走优雅关断再重启
- `self.xatom.shutdown`：经 QueueAction 防抖队列执行 DoShutdown，行为同上关机序列
- `self.xatom.switch_network`：参数校验 `wifi`|`4g`；与当前相同直接返回成功不重启；不同则写 NVS 重启。AddUserOnlyTool——仅服务端可调用
- `self.xatom.get_state`：返回 `hardware.{power,motion,radar,inputs}` 快照 JSON：电量/充放/VBUS/温度、六轴 mg/gyro、雷达 state/distance/signal/版本、GPIO5/16/42 电平
- `self.audio_speaker.set_volume`：0-100，经 codec SetOutputVolume 持久化
- `self.upgrade_firmware`：参数 url(+version)，走 UpgradeFirmware 全流程
- `self.get_device_status`：电量、网络类型/信号、固件版本、当前状态
- `self.get_system_info`：芯片、内存、flash 信息
- `self.assets.set_download_url`：设置语言资源包下载地址（OTA 资源更新用）
- 不存在于 xAtom：screen/camera 系列（无屏无摄像头）、`self.set_press_to_talk`（板内未实例化 PressToTalkMcpTool）

</details>

## 灯环（4 像素 WS2812，`CircularStrip`）

| 行为 | 调用 |
| --- | --- |
| 整环颜色 | `SetAllColor({r,g,b})` |
| 单颗颜色 | `SetSingleColor(index, color)` |
| 逐像素颜色数组 | `SetMultiColors(colors)` |
| 高/低两档亮度基准 | `SetBrightness(default, low)` |
| 闪烁 | `Blink(color, interval_ms)` |
| 呼吸 | `Breathe(low, high, interval_ms)` |
| 旋转流水 | `Scroll(low, high, length, interval_ms)` |
| 渐隐 | `FadeOut(interval_ms)` |
| 状态自动灯效 | `OnStateChanged()` |

<details><summary>完整定义</summary>

**硬件约束**：4 颗 WS2812，RMT 10MHz 驱动，GRB 格式，每颗独立 24-bit 色。所有动画由 esp_timer 周期任务驱动；任何 `Set*Color` 调用会先停掉当前动画再写静态帧——后到的调用总是覆盖先到的

- `SetAllColor` / `SetSingleColor` / `SetMultiColors`：静态写帧，立即停动画。SetSingleColor 是逐像素任意图案的基础
- `SetBrightness(default, low)`：两个亮度基准值（0-255 的 RGB 分量幅度），不是独立调光通道——状态自动灯效用 default 作"亮档"、low 作"暗档"组颜色。xAtom 当前 `SetBrightness(4, 2)`，即亮档 RGB 分量上限 4、暗档 2，整体很暗
- `Blink(color, interval_ms)`：全环同色亮/灭交替，半个周期 interval_ms
- `Breathe(low, high, interval_ms)`：RGB 从 low 逐档爬升到 high 再降回，每 interval_ms 各通道步进 1。同色不同亮度=明暗呼吸；不同色=颜色渐变。周期 ≈ 2 × 最大通道差 × interval_ms
- `Scroll(low, high, length, interval_ms)`：length 颗 high 色块在 low 底色上循环移动，每 interval_ms 移一格。4 像素下 length=1 即单点追逐
- `FadeOut(interval_ms)`：所有像素每周期 RGB 减半，全灭后自动停任务
- `OnStateChanged()`：设备状态→灯效的内置映射——starting=蓝滚、配网=蓝 500ms 闪、idle=渐隐、connecting=蓝常亮、listening/自测=红档常亮、speaking/通知=绿档常亮、升级=绿 100ms 闪、激活=绿 500ms 闪。交互重新设计时这层映射可整体替换

</details>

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

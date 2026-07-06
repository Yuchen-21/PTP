# Jetson AGX Orin ↔ Hesai PTP 同步 Demo

这是一个不依赖 ROS、CyberRT 或 DDS 的底层 PTP 验证 Demo。它将 Jetson AGX Orin 的 `eth0` 配置成硬件时间戳、**优先级最高的** PTP Master，Hesai JT128 或 PandarXT 配置为 PTP Slave，并用雷达点云 UDP 包的 UTC 时间戳做链路验收。直连调试网络中没有其他 Master，因此 Orin 会成为实际 Master。

```text
Orin CLOCK_REALTIME（NTP / RTC；将来可替换为 GNSS）
                         │
                         │ phc2sys（UTC → PTP/TAI，utc_offset=37s）
                         ▼
                eth0 PHC: /dev/ptp0
                         │
                         │ ptp4l, IEEE 1588v2 / UDP-IP, domain 0
                         ▼
              JT128 或 PandarXT（PTP Slave）
                         │
                         ▼
               点云 UDP 的 UTC 微秒时间戳
```

## 当前已验证的平台条件

目标 Orin 已报告：

- 网卡驱动：`nvethernet`（`5.10.120-tegra`）；
- `eth0` 支持硬件发送、接收和原始时钟时间戳；
- `PTP Hardware Clock: 0`，即 `/dev/ptp0`；
- LinuxPTP `ptp4l`、`phc2sys`、`pmc` 版本为 `1.92`。

因此本 Demo 使用 **硬件时间戳**，不是软件 PTP。

## 与雷达手册一致的默认参数

| 参数 | Orin Demo | JT128 | PandarXT |
| --- | --- | --- | --- |
| PTP Profile | IEEE 1588v2 | 默认 1588v2 | 默认 1588v2 |
| 网络传输 | UDP/IP（LinuxPTP `UDPv4`） | 默认 UDP/IP | 默认 UDP/IP |
| Domain Number | 0 | 默认 0 | 默认 0 |
| Master / Slave | Orin Master | Slave | Slave |
| PTP 时间源 | Orin 的 PHC | 默认 PTP | **需要从默认 GPS 改为 PTP** |
| Sync 间隔 | 2 秒 | 兼容默认配置 | 默认 2 秒 |
| Delay Request 间隔 | 1 秒 | 兼容默认配置 | 默认 1 秒 |

`config/hesai-1588v2-udp-master.conf` 显式写入了这些值，避免使用 LinuxPTP 的不确定默认值。

> **PandarXT 的关键前置条件**：网页控制的 `Clock Source` 默认是 `GPS`。接入本 Demo 前，必须将其改为 `PTP`，再确认 `Profile=1588v2`、`PTP Network Transport=UDP/IP`、`PTP Domain Number=0`。JT128 的 `Clock Source` 默认已经是 PTP。

Hesai 手册说明 PTP 使用 UDP 319、320 端口；直连时无需额外放行。若日后经过交换机或启用主机防火墙，需要允许这些 PTP 报文通过。启用 PandarXT VLAN 时 PTP 会中断，应在本 Demo 中保持 VLAN 关闭。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `scripts/check_ptp_capability.sh` | 只读检查网口、PHC、硬件时间戳和 LinuxPTP 工具。 |
| `scripts/configure_lidar_ip.sh` | 显式为连接雷达的网口设置静态 IP，不改默认路由。 |
| `scripts/start_ptp_master.sh` | 启动 `phc2sys` 与 `ptp4l`，让 Orin 成为直连调试网络中优先级最高的 Master。 |
| `scripts/ptp_status.sh` | 查看网口、进程和最近 PTP 日志。 |
| `scripts/stop_ptp.sh` | 仅停止本 Demo 启动的进程。 |
| `tools/hesai_timestamp_monitor.py` | 接收 JT128/PandarXT 点云 UDP，解析包内 UTC 时间戳并记录到 CSV。 |

## 运行步骤

### 1. Orin 平台预检

```bash
cd /home/yyc_orin/extend/YYC/PTP
chmod +x scripts/*.sh tools/hesai_timestamp_monitor.py
./scripts/check_ptp_capability.sh --interface eth0
```

在未接雷达时，脚本会提示 `no carrier`；这只是预期警告。硬件时间戳与 `/dev/ptp0` 检查通过即可。

### 2. 连接并配置雷达网络

接通已供电雷达与 `eth0` 的网线。依据实际雷达 IP，在同一网段为 Orin 配置静态地址。例如，若雷达是 `192.168.1.201`，可执行：

```bash
sudo ./scripts/configure_lidar_ip.sh \
  --interface eth0 \
  --address 192.168.1.100/24
```

此脚本不会添加默认路由，因此 Wi-Fi 的上网和 NTP 不会被 `eth0` 抢走。请用浏览器或 ping 确认可以访问雷达的管理地址。

对于 PandarXT，在网页控制中设置：

```text
Clock Source                PTP
Profile                     1588v2
PTP Network Transport       UDP/IP
PTP Domain Number           0
Time Offset for Lidar Lock  1 us（先保留默认值即可）
```

对于 JT128，确认：

```text
Clock Source                PTP（默认）
PTP Profile                 1588v2（默认）
PTP Network Transport       UDP/IP（默认）
PTP Domain Number           0（默认）
PTP Lock Time Offset        100 us（默认；初次验证可保持）
```

### 3. 确认 Orin 的 UTC 源

没有 GNSS 不妨碍本 Demo，但雷达输出的是 UTC 字段。测试时建议让 Orin 仍通过 Wi-Fi 的 NTP 获得正常的 UTC：

```bash
timedatectl status
date -u
```

`NTPSynchronized=yes` 最理想。没有网络时，PTP 仍会让车内时钟一致，但 UTC 的绝对正确性只能依赖 RTC 或人工设置；日志中应标为 `FREERUN/RTC`，不要标为 GNSS 时间。

### 4. 启动 Orin PTP Master

```bash
sudo ./scripts/start_ptp_master.sh --interface eth0
sudo ./scripts/ptp_status.sh --interface eth0
```

启动脚本完成两件事：

1. `phc2sys -s CLOCK_REALTIME -c /dev/ptp0 -O 37`：将 Orin 的 UTC 系统时间按 PTP/TAI 时间尺度写入 `eth0` 的 PTP Hardware Clock；
2. `ptp4l`：以该 PHC 在 `eth0` 上按 1588v2/UDP-IP/domain 0 发布 PTP 时间。LinuxPTP 1.92 通过 PTP 最佳主时钟算法（BMCA）选主；该配置将 Orin 优先级设为 `1`，直连调试网络中它会成为 Master。

这里的 `37` 是当前 `PTP/TAI - UTC` 的秒差。`config/hesai-1588v2-udp-master.conf` 已显式写入 `utc_offset 37`，启动脚本默认会读取这个值。若未来闰秒规则变化或你要跟随其他 Grandmaster 的配置，可用 `--utc-offset SECONDS` 覆盖。

只有在没有雷达时，才可以使用下列离线预检查模式：

```bash
sudo ./scripts/start_ptp_master.sh --interface eth0 --allow-no-carrier
```

它只能验证进程和配置能启动，**不能作为同步成功的验收结果**。离线检查结束后执行：

```bash
sudo ./scripts/stop_ptp.sh
```

### 5. 雷达侧验收

在雷达网页控制或 PTC/LidarUtilities 中观察 `PTP Status`：

```text
Free Run → Tracking → Locked
```

只有出现 `Locked` 才能证明雷达已锁到 Orin 的 Master 时钟。

- JT128 的 `Locked` 表示主从偏差绝对值小于 `PTP Lock Time Offset`（默认 `100 us`）。
- PandarXT 的默认锁定阈值是 `1 us`；手册给出的典型 PTP 同步准确度为 `≤1 us`。

### 6. 检查点云包 UTC 时间戳

默认点云目的端口通常是 `2368`。选择实际型号执行：

```bash
python3 tools/hesai_timestamp_monitor.py --model pandarxt --port 2368 \
  --csv logs/pandarxt_timestamp.csv

# 或
python3 tools/hesai_timestamp_monitor.py --model jt128 --port 2368 \
  --csv logs/jt128_timestamp.csv
```

工具会解析：

- `Date & Time`：UTC 整秒；
- `Timestamp`：UTC 微秒；
- `UDP Sequence`：用于估计接收序列缺口。

`packet_age_us = Orin receive time - lidar packet UTC` 是**数据包从采集/封包到应用收到的年龄**，包含网络、雷达封包与 Linux 接收调度；它不是 PTP 主从 offset。PTP 是否锁定应以雷达 `PTP Status=Locked` 和其锁定阈值为准。

### 7. 停止

```bash
sudo ./scripts/stop_ptp.sh
```

日志默认保存在 `/var/log/ptp-demo/`：

- `ptp4l.log`：Master 的端口状态与 PTP 事件；
- `phc2sys.log`：`CLOCK_REALTIME + utc_offset → eth0 PHC` 的同步信息。

## 初版验收标准

| 验收项 | 预期结果 |
| --- | --- |
| Orin PTP 能力 | `check_ptp_capability.sh` 通过，且显示硬件 TX/RX 时间戳和 `/dev/ptp0`。 |
| 链路 | 雷达接入后 `eth0` 为 `UP/LOWER_UP`，可访问雷达管理地址。 |
| Master 服务 | `ptp4l`、`phc2sys` 持续运行，日志无启动失败。 |
| Slave 同步 | 雷达页面/工具显示 `PTP Status: Locked`。 |
| 时间戳 | UDP 解析器收到有效包，日期不是 `2000-01-01` 等 Free Run 虚拟时间，并与 Orin UTC 同量级。 |
| 证据留存 | 保存 `/var/log/ptp-demo/*.log`、雷达 Locked 页面截图和时间戳 CSV。 |

## 后续迁移到 3588 / 上车交换机

上层 Demo 不依赖 Orin。迁移时仅需为新板卡重新确认：网卡有硬件 TX/RX timestamp、Linux 暴露 `/dev/ptpX`、`ethtool -T` 报告 PTP Hardware Clock，并调整接口名或配置文件。

日后加入 GNSS 时，应把 GNSS PPS/UTC 作为 Orin/3588 PHC 的上游时间源；`ptp4l → 雷达` 和点云时间戳验收逻辑不变。若 Orin 不再承担车内 Master，也可将其切成 Slave，让 PTP 交换机或专用 Grandmaster 对全车授时。

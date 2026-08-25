## 刷机说明

> **烧录前请先备份**  
> 整片刷写 `*-merged.bin` 会覆盖 Flash 中的程序与 LittleFS。设备上的 `config.json`、截图、游戏记录等用户文件都会被清空。  
> 刷机前请通过 **Config**（`u`）打开 Web 页面：
> - 导出 / 保存配置（设备列表、WiFi、Cursor token 等）
> - 在 `/shots` 导出需要保留的截图

### 下载固件

| 文件 | 用途 |
|------|------|
| `sparks-${TAG}-merged.bin` | 整片烧录（bootloader + 分区表 + 程序 + LittleFS），地址 `0x0` |

程序与资源随版本同步，Release **只发布**合并镜像；日常升级也请刷整片。

### 刷写工具

安装 **esptool**：

```bash
pip install -U esptool
```

也可使用 [M5Burner](https://docs.m5stack.com/en/download) 图形界面烧录 `*-merged.bin`（地址填 `0x0`）。

### 连接设备

USB 连接 Cardputer-ADV，确认串口后替换下方命令中的 `PORT`：

- Windows：`COM3` 等（设备管理器查看）
- macOS：`/dev/cu.usbmodem*`
- Linux：`/dev/ttyACM0` 或 `/dev/ttyUSB0`

### 刷写指令

```bash
esptool.py --chip esp32s3 --port PORT --baud 921600 write_flash \
  --flash_mode qio --flash_freq 80m --flash_size 8MB \
  0x0 sparks-${TAG}-merged.bin
```

### PlatformIO 本地编译

```bash
pio run -e m5stack-cardputer -t upload      # 上传固件
pio run -e m5stack-cardputer -t uploadfs    # 上传 LittleFS
```

本地 `upload` 只写程序分区，一般会保留 LittleFS 里的用户数据；`uploadfs` / 整片 `merged` 则会覆盖文件系统。

### 常见问题

- 如未识别设备，请确认已安装 USB 驱动（详见设备说明书）。
- 刷写失败或设备启动异常，可按住设备按键复位后重试。
- 刷完后若需恢复配置，把备份的 `config.json` 经 Config Web 或本地 `data/config.json` + `uploadfs` 写回设备。

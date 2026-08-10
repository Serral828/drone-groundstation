# Crazyflie 无人机地面站（独立仓库）

[![版本](https://img.shields.io/badge/版本-v1.0.0-blue)]()
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)]()
[![GUI](https://img.shields.io/badge/GUI-PySide6-41CD52?logo=qt&logoColor=white)]()
[![平台](https://img.shields.io/badge/Platform-WSL%20%2F%20Windows-0078D6?logo=windows&logoColor=white)]()
[![无人机](https://img.shields.io/badge/Drone-Crazyflie%202.x-00A0E9)]()
[![智能体](https://img.shields.io/badge/Agent-OpenClaw-7C3AED)]()
[![模型](https://img.shields.io/badge/Models-deepseek%20%2F%20Qwen3.5--2B-4D6BFE)]()
[![视觉](https://img.shields.io/badge/Vision-YOLOv8%20%2B%20OpenCV-FF6F00?logo=opencv&logoColor=white)]()
[![推理](https://img.shields.io/badge/Inference-vLLM-2C8EBB?logo=nvidia&logoColor=white)]()
[![状态](https://img.shields.io/badge/Status-已完成-brightgreen)]()
[![许可](https://img.shields.io/badge/License-EULA-orange)]()

> 本仓库是从原 `drone-navigation` 项目**隔离**出来的地面站 + 无人机控制 +
> OpenClaw 智能体部分（保留完整 git 历史）。网页服务链（`client`/`server`/
> `deployment`/MediaMTX 部署）不在本仓库；如需要 bridge 的 MediaMTX 配合，
> 请自行准备 MediaMTX（原文档中 `deployment/README.md` 的引用已失效）。

## 目录

- [1. 项目简介](#1-项目简介)
- [2. 仓库结构](#2-仓库结构)
- [3. 硬件准备](#3-硬件准备)
- [4. 环境搭建（WSL）](#4-环境搭建wsl)
- [5. 无线电棒：Windows → WSL 附加](#5-无线电棒windows--wsl-附加)
- [6. 配置 config.json](#6-配置-configjson)
- [7. 运行](#7-运行)
- [8. 三种控制方式](#8-三种控制方式)
- [9. OpenClaw 集成](#9-openclaw-集成)
- [10. 视觉与持续监控](#10-视觉与持续监控)
- [11. 飞行安全](#11-飞行安全)
- [12. 无人机控制脚本（extension）](#12-无人机控制脚本extension)
- [13. 研究背景与蒸馏计划](#13-研究背景与蒸馏计划)
- [14. 常见问题（FAQ）](#14-常见问题faq)
- [15. 许可与说明](#15-许可与说明)

---

## 1. 项目简介

一套**独立的桌面无人机地面站**：通过 Crazyradio + cflib 直接无线控制
Crazyflie 微型无人机，直接读取 ESP32 摄像头画面，内置 OpenClaw 智能体，
支持自然语言（微信）指挥、本地视觉检测与持续监控。

**核心特性**

- **直连控制**：不依赖网页服务链，Crazyradio PA + cflib 直接连无人机；
- **实时图传**：ESP32 MJPEG 拉流 + 后台解码，GUI 低开销显示；
- **智能体指挥**：OpenClaw 网关集成，微信 / HTTP / CLI 三通道；
- **本地视觉**：YOLO 人形检测 + HSV 颜色检测，全本地运行；
- **持续监控**：后台巡逻，识别到目标才推送微信，低电量自动休眠；
- **三模型切换**：deepseek-v4-flash / 微调 2B / 未微调 2B 一键切换；
- **多层安全**：E-STOP 急停锁存、运动看门狗、链路看门狗、LOCKED 保护、
  双队列急停通道。

### 1.1 快速开始（三步）

```bash
# 1. 环境：激活 conda 环境并装依赖（含视觉检测额外依赖，见 4.1）
conda activate drone-navigation
pip install -r groundstation/requirements.txt ultralytics opencv-python-headless numpy

# 2. 配置：无线电 attach（见第 5 节）+ 生成并填写 config.json（见第 6 节）
cp groundstation/config.example.json groundstation/config.json

# 3. 启动
cd groundstation && bash run_gui.sh
```

### 1.2 技术栈

| 分类 | 技术 | 说明 |
|---|---|---|
| 语言 | Python 3.12 | 地面站与扩展脚本全部代码 |
| GUI | PySide6 (Qt) | 主界面（仪表/轨迹/视频/日志面板） |
| 无人机通信 | cflib + CRTP | Crazyradio PA 无线直连 |
| 图传 | ESP32-S3 MJPEG | 摄像头画面（后台解码） |
| 智能体 | OpenClaw 网关 | 技能系统 + 函数工具 + 微信渠道 |
| 模型 | deepseek-v4-flash / qwen3.5-2b(-sft) | 三模型一键切换 |
| 推理服务 | vLLM（OpenAI 兼容） | 本地 2B 模型部署 |
| 视觉 | YOLOv8 (ultralytics) + OpenCV | 人形 / 颜色检测 |
| 隧道 | SSH + autossh | 本地访问远端 vLLM（自动重连） |
| 平台 | WSL2 / Windows 11 | 开发与运行环境 |

### 1.3 架构图

```mermaid
flowchart LR
    U[用户<br/>微信 / 键盘 / HTTP] --> O[OpenClaw 网关 :18789]
    O -->|技能 + 工具| GS[地面站服务 :18790]
    O -.->|curl /command| GS
    GS --> CTL[CrazyflieController<br/>双队列 + 看门狗 + 锁存]
    CTL -->|Crazyradio| D[Crazyflie 2.x]
    CAM[ESP32 摄像头] -->|MJPEG| GS
    T[deepseek-v4-flash API] -.-> O
    V[vLLM qwen3.5-2b-sft<br/>SSH 隧道 :6006] -.-> O
```

---

## 2. 仓库结构

```
drone-groundstation/
├── groundstation/                  # 地面站主程序（本仓库核心）
│   ├── main.py                     # GUI 入口
│   ├── cli.py                      # 无界面 CLI（status/takeoff/move/land/estop/serve）
│   ├── run_gui.sh                  # 一键启动（含中文输入法）
│   ├── config.example.json         # 配置模板（复制为 config.json 使用）
│   ├── requirements.txt            # 基础依赖（PySide6 + cflib）
│   ├── README-zh.md                # 地面站完整使用手册（从零开始）
│   ├── OPENCLAW.md                 # OpenClaw 操作接口详细说明
│   ├── PROJECT-DESIGN-zh.md        # 项目设计说明（开题报告/架构原理）
│   ├── install_skill.sh            # 安装 OpenClaw 技能到网关
│   ├── skills/crazyflie-groundstation/SKILL.md   # OpenClaw 技能定义
│   ├── tools/
│   │   ├── switch_model.py         # 模型切换（deepseek/微调2B/未微调2B）
│   │   └── start_vllm_tunnel.sh    # vLLM SSH 隧道（autossh 自动重连）
│   └── app/
│       ├── config.py               # 配置加载
│       ├── controller.py           # 核心：连接/遥测/飞行/急停/旋翼测试/锁存
│       ├── command_server.py       # 本地 HTTP JSON API（18790）
│       ├── openclaw_client.py      # OpenClaw 聊天客户端（SSE + 工具循环）
│       ├── detector.py             # YOLO 人形检测 + HSV 颜色检测
│       ├── monitor.py              # 持续监控巡逻（周期检测 + 微信推送）
│       ├── video.py                # ESP32 MJPEG 拉流 + 后台解码
│       └── ui/                     # PySide6 界面（含日志监控面板）
├── extension/
│   ├── simple_crazyflie/           # 无人机控制脚本（01~05 + 急停）
│   ├── crazyflie_bridge/           # bridge（身份配置/遥测/视频代理）
│   └── assets/                     # 示意图
└── OPERATION-GUIDE-zh.md           # 从 PC 开机到控制无人机的完整操作手册
```

---

## 3. 硬件准备

| 物品 | 说明 |
|---|---|
| Crazyflie 2.x 无人机 | 电池已充电（起飞建议 ≥ 3.9 V，< 3.7 V 拒绝起飞） |
| Crazyradio PA 无线电棒 | 插电脑 USB（VID 1915 / PID 7777） |
| ESP32-S3 摄像头（可选） | 提供视频画面，连手机热点 |
| USB 数据线（备用） | 读/写 EEPROM 身份时用 |

**无人机开机自检**：装电池开机，观察 LED——蓝色常亮 + 绿灯常亮 = 自检完成；
红灯一直闪 = 自检中/异常（持续则拔电池重开）；两个蓝灯 ~1 Hz 闪 = bootloader
模式；起飞后显示 **LOCKED** = 上次异常断电，必须拔电池重启。

---

## 4. 环境搭建（WSL）

地面站跑在 WSL（Ubuntu 22.04）里。

### 4.1 conda 环境

```bash
conda create -n drone-navigation python=3.12 -y
conda activate drone-navigation
pip install -r groundstation/requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

`requirements.txt` 只包含基础依赖（PySide6 + cflib）。**使用视觉检测还需**：

```bash
pip install ultralytics opencv-python-headless numpy -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 4.2 中文字体与输入法（防止界面方块/无法输入中文）

```bash
sudo apt install -y fonts-noto-cjk ibus ibus-libpinyin
```

用 `bash run_gui.sh` 启动会自动处理输入法环境变量；中英文切换默认**左 Shift**。

### 4.3 USB 权限（udev 规则，一次配置）

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="1915", ATTR{idProduct}=="7777", MODE="0666"' | sudo tee /etc/udev/rules.d/99-crazyradio.rules
sudo udevadm control --reload && sudo udevadm trigger
```

---

## 5. 无线电棒：Windows → WSL 附加

地面站跑在 WSL，但 USB 设备要先从 Windows 侧"借"给 WSL（管理员 PowerShell）：

```powershell
usbipd list                       # 找 Crazyradio PA USB Dongle（VID 1915），记 BUSID
usbipd bind --force --busid 1-13  # 只需一次；hrdevmon 警告就加 --force
usbipd attach --wsl --busid 1-13  # 每次 WSL 重启 / 拔插后重跑
```

验证（WSL 里）：

```bash
lsusb | grep 1915
# 应看到: Nordic Semiconductor ASA Bitcraze Crazyradio (PA) dongle
ls -l /dev/bus/usb/001/00X        # 应为 crw-rw-rw-（0666）
```

> **重要**：一个 Crazyradio 同一时间只能被一个程序占用。运行地面站前停掉
> bridge、`01~05_*.py` 等程序。

---

## 6. 配置 config.json

```bash
cd groundstation
cp config.example.json config.json
```

关键字段：

| 字段 | 当前值 | 说明 |
|---|---|---|
| `radio_uri` | `radio://0/12/2M/8A3F5C2D9E` | 与无人机 EEPROM 身份一致，否则连接超时 |
| `camera_url` | `http://10.252.54.107/stream` | ESP32 摄像头，IP 每次连热点可能变 |
| `command_server_port` | `18790` | 本地 HTTP 接口端口 |
| `command_server_token` | 可留空 | 非空则请求需带 `Authorization: Bearer <token>` |
| `monitor.wechat_target` | 可留空 | 监控推送的微信 ID（留空则尝试从日志解析） |
| `openclaw.base_url` | `http://127.0.0.1:18789` | OpenClaw 网关地址 |
| `openclaw.token` | 填网关 token | 见第 9 节 |

**camera_url 同网段要求**：PC 必须和摄像头连**同一个热点**，否则画面永远
"加载中"。部分手机热点会把智能设备分到独立网段并隔离，需在热点设置里关闭
"智能设备专属网络/AP 隔离"后重启摄像头。验证：

```bash
curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://<摄像头IP>/stream   # 应返回 200
```

---

## 7. 运行

### 7.1 GUI

```bash
cd groundstation
conda activate drone-navigation
bash run_gui.sh          # 自动启动输入法并打开窗口
```

### 7.2 CLI（无界面）

```bash
python cli.py status                    # 查看连接/电池/锁定
python cli.py takeoff --height 0.4      # 起飞并悬停
python cli.py move --vx 0.3 --duration 1.5
python cli.py land                      # 受控降落
python cli.py estop                     # 紧急切电机
python cli.py spin-test --power 4000 --duration 2   # 旋翼慢速测试
python cli.py serve                     # 长驻 HTTP 接口（18790）
```

### 7.3 HTTP 接口（OpenClaw/脚本调用）

```bash
curl -s http://127.0.0.1:18790/status
curl -s -X POST http://127.0.0.1:18790/command \
  -H 'Content-Type: application/json' \
  -d '{"action":"takeoff","height":0.4}'
```

`action` 支持：`takeoff` `land` `hover` `stop` `estop` `move` `spin_test`，
外加 `/capture`、`/detect`、`/detect_color`、`/monitor/*`（见第 10 节）。

---

## 8. 三种控制方式

### 8.1 GUI 键盘/按钮

| 按键 | 功能 |
|---|---|
| W / ↑ · S / ↓ · A / ← · D / → | 前后左右平移 |
| Space / Shift | 上升 / 下降 |
| Q / E | 左转 / 右转 |
| T / L / H | 起飞 / 降落 / 悬停 |
| X | **急停**（立即切电机，会锁存） |
| Esc | 停止（立即切电机，不锁存） |

**E-STOP 急停锁存**：按 X 或点急停按钮后，任何通道的起飞/旋翼测试都会被
拒绝，直到**操作员在 GUI 点"解除锁存"**或**对无人机断电重启**（掉线超过
10 秒后重连自动解锁）。锁存状态跨地面站重启保留，远程 agent 没有解锁接口。

### 8.2 微信（ClawBot）

给绑定的 ClawBot 机器人发自然语言指令即可，OpenClaw 通过
`openclaw-weixin` 渠道接收、按技能执行并回传（含图片）：

- "检查无人机状态，能不能起飞"
- "起飞到 0.4 米并悬停"
- "逐个慢速转四个旋翼做测试"
- "截一张图发给我"
- "识别画面里的人"
- "立即急停"

### 8.3 CLI / HTTP

见 7.2 / 7.3，适合脚本与自动化。

---

## 9. OpenClaw 集成

### 9.1 开启网关聊天端点（一次）

编辑 `~/.openclaw/openclaw.json`，在 `gateway` 下加：

```json
"http": { "endpoints": { "chatCompletions": { "enabled": true } } }
```

重启网关：

```bash
export PATH="$HOME/node-v22.23.2-linux-x64/bin:$PATH"
openclaw gateway stop
sleep 2
setsid nohup openclaw gateway --port 18789 > ~/openclaw.log 2>&1 < /dev/null &
```

验证：`curl -s http://127.0.0.1:18789/health` → `{"ok":true,"status":"live"}`。
把 `gateway.auth.token` 填到 `config.json` 的 `openclaw.token`。

### 9.2 安装技能（改技能后要重装并重启网关）

```bash
cd groundstation
bash install_skill.sh     # 安装到 ~/.openclaw/workspace/skills/crazyflie-groundstation/
```

### 9.3 模型切换（1 / 2 / 3）

```bash
python3 tools/switch_model.py          # 交互菜单：键入 1/2/3
python3 tools/switch_model.py 1        # deepseek-v4-flash（云端，thinking=medium）
python3 tools/switch_model.py 2        # qwen3.5-2b-sft 微调模型（本地 :6006，thinking=low）
python3 tools/switch_model.py 3        # qwen3.5-2b 未微调模型（本地 :6008，thinking=low）
```

切换会自动：备份配置 → 注册/更新 provider → 改主模型 → 联动 thinking →
**强制清空旧会话上下文**（旧会话移到带时间戳备份）→ 重启网关 → 向微信发送
"会话已重置"通知。可选项：`--keep-context`（保留上下文）、`--no-notify`
（不发通知）、`--thinking off|low|medium|...`（临时档位）。

### 9.4 本地模型 SSH 隧道（autossh 自动重连）

本地 2B 模型跑在算力平台，通过 SSH 隧道访问：

```bash
bash tools/start_vllm_tunnel.sh start    # 启动（断线自动重连，SSH 密钥免密）
bash tools/start_vllm_tunnel.sh status
bash tools/start_vllm_tunnel.sh stop
```

隧道把本地 6006/6008 转发到服务器对应端口；WSL/电脑重启后需重新 start。

---

## 10. 视觉与持续监控

| 指令示例 | 后端 | 返回 |
|---|---|---|
| "截一张图发给我" | `GET /capture` | 最新一帧 JPEG |
| "识别画面里的人" | `POST /detect`（YOLO 本地） | 人数/置信度 + 标注图 |
| "找红色/绿色/蓝色物块" | `POST /detect_color`（HSV） | 数量/位置 + 标注图 |
| "每 30 秒监控红色物块，识别到才通知" | `POST /monitor/start` | 后台巡逻，命中推微信，低电量自动休眠 |

监控相关：`GET /monitor/status`、`POST /monitor/stop`。
模型只消费结构化结果（文本 JSON + 文件路径），**图片像素不进模型上下文**。

---

## 11. 飞行安全

1. 电池 ≥ 3.9 V 再飞（< 3.7 V 地面站拒绝起飞）；
2. 飞行前做旋翼慢速测试（`spin-test`）；
3. 起飞前确认净空 ≥ 2 m、拔掉 USB 线、无人机不在 LOCKED 状态；
4. 运动看门狗：0.5 秒无新指令自动回悬停；
5. **停止/急停会直接切电机，空中会掉下来**——优先用降落；
6. LOCKED 必须断电重启；
7. 一个时刻只有一个程序占用无线电；
8. 空中急停是坠机式急停，仅紧急使用；
9. **急停后锁存**：只有 GUI"解除锁存"或无人机重启可解，远程 agent 无解锁接口。

---

## 12. 无人机控制脚本（extension）

### 12.1 simple_crazyflie（入门四件套 + 旋翼测试）

按顺序运行（脚本顶部 `URI` 常量须与无人机 EEPROM 身份一致）：

| 脚本 | 用途 |
|---|---|
| `01_connect.py` | 验证无线链路、读电池电压 |
| `02_telemetry.py` | 实时读取传感器数据 |
| `03_propellers.py` | 验证每个旋翼方向 |
| `04_flying.py` | 解锁、起飞、悬停、降落 |
| `05_spin_test.py` | 单个电机慢速测试（按 X 急停） |
| `emergency_key.py` | 键盘急停监听 |

> 原文档引用的 `deployment/README.md`（USB 权限）在本仓库已不存在，
> 权限配置见本文档第 4.3 节。

### 12.2 crazyflie_bridge（bridge）

| 文件 | 用途 |
|---|---|
| `provision_drone.py` | 读/写无人机 EEPROM 身份（`--read-only` 读取） |
| `telemetry_relay.py` | 遥测中继到服务器 WebSocket |
| `video_stream_proxy.py` | 视频流代理（MJPEG → MediaMTX） |
| `motion_control_ws.py` | 网络控制 WebSocket 服务 |
| `start_bridge.sh` | 一键启动 bridge（需自行准备 MediaMTX） |

bridge 面向原网页服务链（需要 MediaMTX/后端），隔离仓库中保留代码但不含
部署脚本；地面站直连控制不需要 bridge。

---

## 13. 研究背景与蒸馏计划

本项目同时是一个课程/毕设方向：**基于 LLM 智能体的无人机自然语言指挥 +
模型蒸馏**。

### 13.1 背景

- 模拟"公司保护数据安全"场景：推理阶段模型私有化部署，数据不出内网；
- 通过 **SFT 蒸馏**，把云端教师模型（deepseek-v4-flash）的能力迁移到本地
  小模型（qwen3.5-2b-sft），降低延迟与成本、保护数据；
- **数据边界决策**：训练阶段调用外部 API 生成数据可接受（数据出网），
  推理阶段本地化——详见原仓库 `docs/adr/0001` 与
  `groundstation/PROJECT-DESIGN-zh.md`。

### 13.2 三臂对比

同一测试集上对 **基础 2B（未微调）/ 蒸馏后 2B / deepseek-v4-flash** 三者的
系统化对比，指标包括工具调用成功率、安全规则遵守率、任务完成率、幻觉率、
延迟与成本。评估用离线 mock 执行器（固定脚本化遥测），实机只做端到端验证，
不做效果对比。

### 13.3 相关文档

- `groundstation/PROJECT-DESIGN-zh.md`：开题报告（架构/原理/选型/验证）；
- `groundstation/README-zh.md`：地面站完整使用手册；
- `groundstation/OPENCLAW.md`：OpenClaw 接口与安全规则；
- `OPERATION-GUIDE-zh.md`：从 PC 开机到控制无人机的完整操作记录。

---

## 14. 常见问题（FAQ）

| 现象 | 处理 |
|---|---|
| `Cannot find a Crazyradio Dongle` | 无线电没 attach：`usbipd attach --wsl --busid X`，`lsusb \| grep 1915` 确认 |
| attach 报 `Device in error state` | `usbipd detach --busid X` → 等 2 秒 → 重新 attach |
| 连接超时 `Too many packets lost` | radio_uri 与 EEPROM 身份不一致；或无人机没开机 |
| LOCKED 拒绝起飞 | 无人机断电重启 |
| 急停后无法起飞 | E-STOP 锁存：GUI 点"解除锁存"或无人机断电重启 |
| 视频一直加载 | PC 与摄像头必须同网段；`camera_url` IP 变了；`curl http://<IP>/stream` 验证 |
| 切 2B 报 vLLM 不可达 | 隧道断了：`bash tools/start_vllm_tunnel.sh status` → `start` |
| OpenClaw 报模型不可用/404 | 本地 provider baseUrl 必须带 `/v1`（切换工具已处理） |
| OpenClaw 输出乱码/多语言混杂 | 2B 模型扛不住完整上下文：切回 flash（`switch_model.py 1`），或 `/new` 开新会话 |
| 上下文残留影响切换后表现 | 切换工具默认强制清空旧会话；微信 App 聊天记录只能手动删 |
| 中文显示方块 | `sudo apt install -y fonts-noto-cjk` |
| 输入框无法输入中文 | 用 `bash run_gui.sh` 启动（自动配 ibus） |
| PySide6 报 libxcb 错误 | `sudo apt install libxcb-cursor0 libxkbcommon-x11-0 libxcb-icccm4 libxcb-keysyms1` |

---

## 15. 许可与说明

- **版本**：v1.0.0（对应原仓库 `006_v3` 分支隔离快照；后续按功能迭代递增，
  建议用 git tag 管理：`git tag v1.1.0 && git push origin v1.1.0`）；
- `LICENSE`：沿用原项目许可；
- `groundstation/config.json`、`cache/`、`*.pt` 模型文件均为本地运行产物，
  已加入 `.gitignore`，不会提交；
- 本地模型与 OpenClaw 网关配置（`~/.openclaw/`）属于运行环境，不在仓库内。

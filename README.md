<div align="center">

# GMR Optimizer

**面向人形机器人的动作重定向、后处理、仿真预览与逐帧轨迹编辑工作台**

开箱即用的 Linux 便携桌面 Web 应用 · 内置运行环境，无需手动配置 Conda / Python

[中文](README.md) · [English](README.en.md) · [完整使用教程](USER-GUIDE.md) · [AI 调试指南](AI-GUIDE.md) · [**下载最新版本**](https://github.com/bxirobotics/bxi_gmr_release/releases/latest)

<br/>

<img src="docs/images/ui-editor-dark.png" alt="GMR Optimizer 动作编辑器（深色模式）" width="100%" />

</div>

---

## 界面一览

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/ui-workspace-light.png" alt="单文件重定向工作台（浅色模式）" width="100%" />
      <sub><b>单文件重定向工作台</b> · 浅色低眩光主题</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/ui-batch-dark.png" alt="批量队列工作台（深色模式）" width="100%" />
      <sub><b>批量重定向队列</b> · 深色模式切换</sub>
    </td>
  </tr>
</table>

---

## 核心特性

- **多源动作输入**：支持 `HMR / FlowHMR SMPL-H (.npz / .bvh)`、`GVHMR (.pt)`、`AMASS / SMPL-X (.npz)`、`Xsens / Lafan1 / Nokov / SOMA (.bvh)` 与离线 FBX，上传即自动识别格式。
- **内置机器人资产**：精简内置 **`ELF3（带手）`**、**`ELF3（不带手）`** 与 **`Unitree G1`**，并保留外置可编辑 IK 参数（`config/ik_configs/`）。
- **逐帧动作编辑器**：支持标准 `robot_motion.pkl` 与 ELF3 `.npz` 双向编辑，提供高清实时播放、质心 / 支撑区叠加、自碰撞紫色高亮、区间去毛刺平滑与一键重心移入支撑区。
- **双色现代界面**：单文件 / 批量 / 动作编辑器三页统一架构，支持浅色 / 深色主题即时切换与局域网令牌访问。

| 内置机器人资产 | ID | 自由度 | 说明 |
| :--- | :--- | :---: | :--- |
| **ELF3（带手）** | `elf3` | 29 DoF | 默认推荐，支持手部避障与完整编辑 |
| **ELF3（不带手）** | `elf3_no_hands` | 29 DoF | 轻量化无手配置，兼容全部 ELF3 流程 |
| **Unitree G1** | `unitree_g1` | 29 DoF | 标准 29 DoF 全身重定向与预览 |

---

## 快速开始

> **环境要求**：Linux `x86_64`（推荐 Ubuntu 22.04）· 约 3 GB 可用磁盘空间 · Chrome / Chromium 等现代浏览器 · 桌面 OpenGL 环境（用于 MuJoCo 仿真窗口）。

### 1. 下载与校验

从 [Releases](https://github.com/bxirobotics/bxi_gmr_release/releases/latest) 下载 `GMR-Optimizer-linux-x86_64.tar.gz` 与 `.sha256` 校验文件：

```bash
sha256sum -c GMR-Optimizer-linux-x86_64.tar.gz.sha256
```

### 2. 解压并启动

```bash
tar -xzf GMR-Optimizer-linux-x86_64.tar.gz
cd GMR-Optimizer-Protected-linux-x86_64-20261221
./GMR-Optimizer
```

首次启动会自动初始化内置运行环境并打开浏览器。初始化完成后请勿移动解压目录；如需更换路径，请在目标位置重新解压原始归档。

<details>
<summary><b>常用入口、局域网模式、IK 调参与 SMPL-X 模型说明</b></summary>

#### 常用脚本
- `./GMR-Optimizer` — 启动本地 Web 服务（默认 `127.0.0.1:7870`）
- `./GMR-Optimizer --lan` — 局域网启动（终端输出带访问令牌的 URL，请勿分享给不可信设备）
- `./Stop-GMR-Optimizer` — 停止后台服务
- `./Open-User-Data` — 打开任务产物、日志与数据库目录（默认位于 `user_data/`，首次启动前可通过 `GMR_PORTABLE_DATA_DIR` 自定义）

#### 修改 IK 权重与配置
可编辑的 IK JSON 位于解压目录的 `config/ik_configs/`，修改后重新提交转换任务即生效，无需重启服务。删除某个外部 JSON 时会自动回退到内置默认配置。

#### 安装 SMPL-X 模型（可选）
受模型许可限制，发布包不包含 `SMPLX_NEUTRAL.npz`。BVH 转换、FlowHMR、PKL/NPZ 编辑、后处理与仿真可直接使用；如需处理 SMPL-X / AMASS / GVHMR，请自行取得授权后执行：

```bash
./Install-SMPLX-Model /path/to/SMPLX_NEUTRAL.npz
```

</details>

---

## 更新日志

### `v2026.12.21`
- **全新工作台与深色模式**：重构单文件与批量页面布局，新增浅色 / 深色主题切换，精简工作流入口。
- **动作编辑器增强**：全面提升播放状态 3D 渲染清晰度，优化 SONIC / RGMT 朝向与关节顺序兼容，支持重心 / 支撑区修正与自碰撞紫色高亮。
- **FlowHMR 全面适配**：新增 `BVH FlowHMR (SMPL-H)` 输入类型，并为 FlowHMR 重定向加入基于立正双脚支撑的全局悬空高度自动补偿。
- **核心与资产精简**：合并核心 IK / 后处理 / 编辑器性能优化；发行版内置资产精简为 `ELF3（带手）`、`ELF3（不带手）` 与 `Unitree G1`。

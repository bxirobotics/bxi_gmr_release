# GMR Optimizer Demo

[中文](README.md) | [English](README.en.md)

GMR Optimizer 是面向机器人动作重定向、后处理、仿真预览和轨迹编辑的 Linux 桌面 Web 工具。发布包已经包含运行环境，客户无需单独安装 Conda 或 Python。

需要让 AI 助手协助导入、调试或修改 IK 权重时，请先让它阅读 [AI 使用与调试指南](AI-GUIDE.md)。

第一次使用请阅读 [完整使用教程](USER-GUIDE.md)，其中逐项说明了四个页面和全部常用操作。

## 下载

请从仓库右侧的 [Releases](https://github.com/bxirobotics/bxi_gmr_release/releases) 页面下载最新版本：

- `GMR-Optimizer-linux-x86_64.tar.gz`：程序包
- `GMR-Optimizer-linux-x86_64.tar.gz.sha256`：SHA256 校验文件

下载后校验：

```bash
sha256sum -c GMR-Optimizer-linux-x86_64.tar.gz.sha256
```

## 系统要求

- Linux x86_64，建议 Ubuntu 22.04
- 约 3 GB 可用磁盘空间用于解压和任务数据
- Chromium、Chrome 或其他现代浏览器
- MuJoCo 窗口仿真需要桌面显示和 OpenGL 环境

## 快速启动

```bash
tar -xzf GMR-Optimizer-linux-x86_64.tar.gz
cd GMR-Optimizer-Protected-linux-x86_64-20260902
./GMR-Optimizer
```

首次启动会准备内置运行环境，完成后自动打开 GMR Web。首次启动后不要移动已解压目录；需要更换位置时，请在目标位置重新解压原始压缩包。

常用入口：

- `GMR-Optimizer`：启动 GMR Web
- `Stop-GMR-Optimizer`：停止 GMR Web
- `Open-User-Data`：打开任务、日志和数据库目录
- `Install-SMPLX-Model`：安装客户自行取得授权的 SMPL-X 模型

## 修改 IK 配置

可编辑的 IK JSON 位于解压目录的 `config/ik_configs/`。修改重定向目标、权重或约束后，重新提交转换任务即可生效，不需要重新编译或重启服务。

修改前建议备份原 JSON。程序还保留了内嵌默认配置：外部 JSON 存在时优先读取外部版本；删除某个外部 JSON 后，该项会回退到内嵌默认版本。

局域网启动：

```bash
./GMR-Optimizer --lan
```

终端会显示带访问令牌的地址，请勿将该地址发送给不可信设备。

## SMPL-X 模型

由于模型许可限制，发布包不包含 `SMPLX_NEUTRAL.npz`。BVH 转换、PKL/NPZ 编辑、后处理和仿真等不依赖 SMPL-X 的功能可以直接使用。

如需处理 SMPL-X、AMASS 或 GVHMR 输入，请自行取得模型授权并运行：

```bash
./Install-SMPLX-Model /path/to/SMPLX_NEUTRAL.npz
```

## 数据位置

任务、日志和数据库默认保存在程序目录的 `user_data/` 下。除 `config/ik_configs/` 外，请勿手工修改 `app/` 和 `runtime_env/`。

需要将数据放到其他磁盘时，可在首次启动前设置：

```bash
export GMR_PORTABLE_DATA_DIR=/path/to/gmr-data
./GMR-Optimizer
```

## 当前版本

`v2026.09.04` 修复了批量处理只能提交第一个文件的问题。批次中的所有输入文件现在可以依次创建任务，并在提交完成后清理临时上传数据。

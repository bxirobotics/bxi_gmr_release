# GMR Optimizer AI 使用与调试指南

本文档面向协助客户使用 GMR Optimizer 的 AI 助手。阅读本文件后，AI 应优先依据实际任务日志、`job.json` 和可编辑 IK JSON 判断问题，不应猜测文件格式、关节名称或参数含义。

## 1. 工作边界

将客户解压后的程序目录记为 `<GMR_ROOT>`。

可以修改：

- `<GMR_ROOT>/config/ik_configs/*.json`
- 客户自己的输入文件、输出目录和 `user_data/`

不要修改：

- `<GMR_ROOT>/app/` 中的 `.so`、Shell 脚本和机器人资产
- `<GMR_ROOT>/runtime_env/`
- `<GMR_ROOT>/user_data/runtime/db/gmr_job_db.sqlite`

算法实现已编译为 `.so`。IK JSON 是公开给客户调整的参数层，程序会优先加载外部 JSON；某个外部 JSON 被删除时，程序才回退到内嵌默认配置。

AI 修改配置前必须：

1. 保存原输入、机器人、GMR 引擎、输出 FPS 和后处理设置。
2. 关闭自动后处理，先生成 GMR 基线，区分重定向问题和后处理问题。
3. 备份将要修改的 JSON。
4. 每轮只改一个问题相关的一组参数。
5. 校验 JSON 后，用同一输入重新提交任务并对比。

## 2. 启动与停止

```bash
cd <GMR_ROOT>
./GMR-Optimizer
```

首次启动会准备内置环境，完成后默认打开：

```text
http://127.0.0.1:7870/
```

其他命令：

```bash
# 不自动打开浏览器
./GMR-Optimizer --no-browser

# 端口被占用时更换端口
./GMR-Optimizer --no-browser --port 7871

# 局域网访问，会生成访问令牌
./GMR-Optimizer --lan

# 停止服务
./Stop-GMR-Optimizer

# 打开任务、日志和数据库目录
./Open-User-Data
```

服务检查：

```bash
curl http://127.0.0.1:7870/health
curl http://127.0.0.1:7870/api/capabilities
```

局域网模式下，除首页、静态文件和 `/health` 外，API 需要令牌：

```bash
TOKEN="$(cat <GMR_ROOT>/user_data/runtime/gmr_web.token)"
curl -H "X-GMR-Token: $TOKEN" http://127.0.0.1:7870/api/capabilities
```

首次启动后不要移动 `<GMR_ROOT>`。需要换位置时，应在新位置重新解压原始压缩包。

## 3. Web 中的四种工作流

### 单文件

用于验证一条动作。依次选择文件、GMR 引擎、输入类型、机器人和输出 FPS。建议第一次：

- 输入类型能确定时手动选择，不依赖 `auto`。
- GMR 引擎先用日常推荐的“优化版 GMR”；需要定位问题时再与“原版 GMR”对比。
- 关闭“自动后处理”，先检查 `robot_motion.pkl`。
- 确认原始重定向正确后，再单独生成后处理动作。

### 批量

一组文件共用相同设置，每个文件创建独立任务。批量返回中的单个错误不代表其他文件失败。若只生成一个任务，应查看页面反馈和服务版本；`v2026.09.04` 已修复批次临时目录被提前删除的问题。

### PKL 后处理

只接受标准 GMR `robot_motion.pkl`，不会重新运行 GMR。必需字段：

```text
fps                 标量
root_pos            [T, 3]，单位 m
root_rot            [T, 4]，四元数 xyzw
dof_pos             [T, D]，单位 rad
```

训练用 motion-lib PKL、任意 Python pickle 或改后缀得到的 `.pkl` 不能直接使用。

### PKL 编辑器

接受：

- 标准 GMR robot motion `.pkl`
- 可识别的 ELF3 motion `.npz`
- 可识别的 ELF3 MuJoCo rollout `.npz`

编辑器不能把任意 SMPL-X/AMASS `.npz` 当作 ELF3 动作打开。源人体 NPZ 应先在“单文件”页面重定向为机器人动作。

主要操作：

- 左键框选工作范围，右键框选播放范围。
- 当前通道可以选 Root Z 或一个 DoF。
- “去毛刺平滑”只修改工作范围内的当前通道。
- “重心移入支撑区”修改当前工作范围，并应配合质心/投影/支撑区域预览检查。
- “撤销修改”和“撤销工作区”是两套历史。
- 只有点击“保存编辑版”后才生成编辑结果。

## 4. 输入类型与配置文件

| 输入 | Web 输入类型 | 常用 ELF3 配置 |
|---|---|---|
| GVHMR `hmr4d_results.pt` | `gvhmr_smplx` | `gvhmr_to_elf3.json` |
| SMPL-X `.npz` | `smplx_npz` | `smplx_to_elf3.json` |
| AMASS `.npz` | `amass_npz` | `amass_to_elf3.json` |
| Xsens / 3DSM `.bvh` | `bvh_xsens` | `bvh_xsens_to_elf3.json` |
| Lafan1 `.bvh` | `bvh_lafan1` | `bvh_lafan1_to_elf3.json` |
| Nokov `.bvh` | `bvh_nokov` | `bvh_nokov_to_elf3.json` |
| SOMA `.bvh` | `bvh_soma` | `bvh_soma_to_elf3.json` |
| 离线 FBX 帧 `.pkl` | `fbx_offline` | `fbx_offline_to_elf3.json` |

G1 通常使用同名的 `_to_g1.json`。并非每个输入类型都支持每个机器人，应以 `/api/capabilities` 和 Web 下拉框为准。

Xsens + ELF3 的实验引擎使用：

- `test`：`bvh_xsens_to_elf3_test.json`
- `test2`：`bvh_xsens_to_elf3_test2.json`

`auto` 会根据扩展名判断 PT/NPZ/PKL，并读取 BVH 骨骼名判断 Xsens、Lafan1、Nokov 或 SOMA。自动识别失败时应手动选择真实来源，不能仅根据扩展名猜测。

SMPL-X、AMASS 和 GVHMR 输入需要客户自行取得授权的 `SMPLX_NEUTRAL.npz`：

```bash
cd <GMR_ROOT>
./Install-SMPLX-Model /path/to/SMPLX_NEUTRAL.npz
```

## 5. 输出与证据位置

默认任务目录：

```text
<GMR_ROOT>/user_data/runtime/jobs/<源文件名>_<日期时间>/
```

常见产物：

```text
input.*                  任务使用的输入副本
job.json                 设置、状态、错误、日志和产物路径
robot_motion.pkl         原始 GMR 动作
robot_motion.csv         原始动作 CSV（请求生成后出现）
robot_preview.mp4        原始动作视频（请求生成后出现）
motion_*.pkl             后处理动作
motion_*.csv             后处理 CSV
preview_*.mp4            后处理视频
quality_*.json           后处理质量报告
*_edited.pkl / *.npz     编辑器保存结果
```

同一次诊断中，AI 应记录任务 ID 和任务文件夹，不要把不同任务的 `robot_motion.pkl` 混在一起比较。

## 6. IK JSON 字段

基础字段：

- `robot_root_name`：机器人根 body 名称，不应随意修改。
- `human_root_name`：输入人体根节点名称，必须真实存在于输入骨架。
- `ground_height`：目标数据的地面高度偏置，单位 m。
- `human_height_assumption`：配置标定时假设的人体高度，单位 m。
- `human_scale_table`：人体各节点相对根节点的位置缩放比例。
- `use_ik_match_table1/2`：是否启用对应求解阶段。
- `ik_match_table1/2`：两阶段 IK 任务。程序先求解 table1，再求解 table2。

每个 IK 条目的结构是：

```json
"机器人 frame 名": [
  "人体节点名",
  位置权重,
  旋转权重,
  [位置偏移_x, 位置偏移_y, 位置偏移_z],
  [四元数_w, 四元数_x, 四元数_y, 四元数_z]
]
```

可选的第六项是 frame 类型，只能是 `"body"` 或 `"site"`。

参数含义：

- 位置权重越大，机器人 frame 越强地追踪人体目标位置。
- 旋转权重越大，机器人 frame 越强地追踪人体目标朝向。
- 权重是优化代价，不是角度、百分比或物理刚度。
- 某一权重设为 `0` 会关闭该条目的对应位置或旋转约束。
- 位置偏移单位是 m。
- 配置中的旋转偏移四元数顺序是 `wxyz`，不是 GMR PKL 根旋转使用的 `xyzw`。
- 四元数应保持归一化。不了解坐标系时不要凭视觉直接重排符号或分量。

部分配置还包含：

- `velocity_limits`：关节速度限制。
- `collision_avoidance`：碰撞距离、增益和碰撞组。
- `support_foot`：支撑脚识别和任务权重倍率。
- `stability` / `gravity_com`：稳定性或 COM 约束。
- `posture_regularization`：关节姿态偏置和正则权重。
- `input_preprocessing`：输入异常值预处理。

这些高级约束不是所有输入都适用。某个配置默认关闭时，不应为“看起来更稳定”而一次全部打开。

## 7. 修改权重的标准流程

以下命令均在 `<GMR_ROOT>` 执行。

### 备份

```bash
cp config/ik_configs/bvh_xsens_to_elf3.json \
   config/ik_configs/bvh_xsens_to_elf3.json.bak
```

### 校验 JSON

```bash
./runtime_env/bin/python -m json.tool \
  config/ik_configs/bvh_xsens_to_elf3.json >/dev/null
```

### 回退本轮修改

```bash
cp config/ik_configs/bvh_xsens_to_elf3.json.bak \
   config/ik_configs/bvh_xsens_to_elf3.json
```

### 调参原则

1. 用固定输入生成关闭后处理的基线。
2. 找到 `job.json` 中的 `ik_config`，确认实际使用的文件。
3. 先判断问题来自位置追踪、朝向追踪、缩放、地面还是输入数据。
4. 单次通常调整相关权重的 10% 到 25%，不要直接放大十倍。
5. 左右肢体应保持对称修改，除非源数据问题明确只在一侧。
6. 重新提交同一输入，比较相同帧和相同相机视角。
7. 原始 GMR 正确而后处理错误时，应恢复 IK JSON，转而检查后处理流程。

不要直接修改旧任务文件夹里的 `job.json` 试图重跑。新配置只对新提交的转换任务生效。

## 8. 常见动作问题如何定位

### 双脚距离过近

先检查源人体髋、膝、踝目标是否本来就窄。若源数据正确，再检查：

- `human_scale_table` 中髋腿和脚节点缩放是否过小。
- 左右 ankle/foot 的位置权重是否太低。
- 腰部位置约束是否远高于双脚，导致腿部任务让步。

不要用 `ground_height` 修复脚间距。

### 脚掌倾斜错误

区分脚的位置和朝向：

- 脚落点正确但倾斜错误，优先检查 foot/ankle 的旋转权重和旋转偏移。
- 脚朝向正确但位置漂移，检查位置权重和位置偏移。
- 左右脚同时反向时，优先怀疑坐标系或四元数偏移，不要分别乱调两侧。

### 手臂被拉直

常见原因是腕部位置任务过强，肘部任务无法同时满足。可小幅降低 wrist/hand 位置权重，或提高 elbow 的相关约束；每次只改一项并确认手部轨迹没有明显丢失。

### T Pose 附近肩部反向

这是肩部欧拉分支或结构奇异点的典型表现。Xsens + ELF3 可先比较 `test` 引擎，不要覆盖默认 Xsens 配置。`test2` 在 `test` 基础上还处理下肢孤立坏点。

### 腿抖动

先关闭后处理并对比源骨架：

- 源骨架也抖：输入数据问题。
- 原始 GMR 抖、源骨架不抖：可能是相邻 IK 任务竞争、奇异点或权重过强。
- 原始 GMR 不抖、后处理后抖：后处理流程或强度问题，不应继续改 IK 权重。

### 整体悬空或穿地

依次检查：

1. 源数据 root 和脚底高度。
2. 配置的 `ground_height`。
3. Web 的“离地安全量”。
4. 后处理是否再次改变 root Z。

只用小步长修改地面参数，例如每轮 `0.005` 到 `0.01 m`。真实跳跃动作不能用全局下压掩盖。

### 重心不稳定

IK 视觉匹配不等于动力学稳定。先在 PKL 编辑器打开“质心 / 投影 / 支撑区域”，定位具体帧。局部问题可在工作范围使用“重心移入支撑区”；真机前仍需控制器或动力学 rollout 验证。

## 9. API 导入示例

日常使用优先 Web 页面。需要 AI 自动提交时，可使用本地 API。

单文件 Xsens BVH：

```bash
curl -X POST http://127.0.0.1:7870/api/jobs/upload \
  -F "file=@/path/to/motion.bvh" \
  -F "source_type=bvh_xsens" \
  -F "robot=elf3_no_hands" \
  -F "retarget_backend=optimized" \
  -F "output_fps=50" \
  -F "generate_video=false" \
  -F "auto_postprocess=false"
```

批量 SOMA BVH：

```bash
curl -X POST http://127.0.0.1:7870/api/jobs/batch-upload \
  -F "files=@/path/to/first.bvh" \
  -F "files=@/path/to/second.bvh" \
  -F "source_type=bvh_soma" \
  -F "robot=elf3_no_hands" \
  -F "retarget_backend=original" \
  -F "output_fps=50" \
  -F "auto_postprocess=false"
```

查看任务：

```bash
curl http://127.0.0.1:7870/jobs
curl http://127.0.0.1:7870/jobs/<JOB_ID>
```

局域网模式下为这些命令增加：

```text
-H "X-GMR-Token: $TOKEN"
```

## 10. 调试证据清单

AI 在提出修改前，应向客户收集：

- 输入文件名、真实来源格式和一小段问题帧范围。
- 目标机器人：`elf3`、`elf3_no_hands` 或 `unitree_g1`。
- GMR 引擎、输出 FPS、离地安全量。
- 是否启用自动后处理，以及 profile/pipeline。
- 任务 ID、错误摘要、任务日志。
- 对应任务目录中的 `job.json`。
- 原始 GMR 与后处理动作在同一帧、同一视角的截图或视频。
- 当前使用的 IK JSON 和它相对默认版的差异。

诊断命令：

```bash
# 服务日志
tail -n 200 <GMR_ROOT>/user_data/runtime/gmr_web.log

# 查找最近任务
find <GMR_ROOT>/user_data/runtime/jobs -maxdepth 2 -name job.json \
  -printf '%T@ %p\n' | sort -nr | head

# 查看任务配置和错误
./runtime_env/bin/python -m json.tool \
  <GMR_ROOT>/user_data/runtime/jobs/<任务目录>/job.json

# 比较客户配置与备份
diff -u config/ik_configs/<配置>.json.bak \
        config/ik_configs/<配置>.json
```

若服务无法启动，使用 `./GMR-Optimizer --no-browser` 保留终端输出，并检查：

- 系统是否为 Linux x86_64。
- 解压目录是否有写权限。
- 是否在首次启动后移动过目录。
- 默认端口是否被占用。
- 压缩包 SHA256 是否正确。

若 MuJoCo 仿真打不开但 Web 正常，优先检查桌面会话、`DISPLAY` 和 OpenGL；这通常不是 IK JSON 问题。

## 11. AI 输出要求

AI 给客户建议时应明确写出：

1. 判断依据和仍不确定的部分。
2. 要修改的准确 JSON 路径。
3. 修改前值、修改后值和修改理由。
4. JSON 校验命令。
5. 固定输入的复测步骤。
6. 明确的回退命令。

在没有日志、任务设置和前后对比时，不应一次改动多个关节、多个求解阶段或高级稳定性约束。

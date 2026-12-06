# Rock Paper Scissors AI — 项目 Wiki

基于 OpenCV + YOLO 的实时石头剪刀布手势识别游戏。全部逻辑集中在单文件 [app.py](../app.py) 中，通过摄像头识别手势并与 AI 对手对战。

## 1. 目录结构

```text
.
├── app.py            # 主程序：检测、UI 渲染、游戏状态机、主循环
├── model.pt          # YOLO 权重，检测 rock / paper / scissors
├── images/
│   ├── rock.png      # AI 出拳展示图
│   ├── paper.png
│   ├── scissors.png
│   └── snapshots-*.jpg
├── README.md
└── LICENSE
```

## 2. 环境与运行

```bash
pip install opencv-python ultralytics numpy
python app.py
```

要求：

- 必须有可用摄像头（程序启动即枚举 0–5 号设备，失败直接退出）。
- 必须有图形桌面（使用 `cv2.imshow` 显示窗口）。
- 必须在仓库根目录运行，因为 `model.pt` 和 `images/` 使用相对路径。
- **Python 版本**：torch 对 Python 3.14 暂无可用轮子，建议使用 3.11 / 3.12。

## 3. 代码分层

`app.py` 按职责自上而下分为这些区块：

| 区块 | 位置 | 职责 |
|---|---|---|
| 颜色与字体常量 | `C`、`FONT`、`GESTURE_LABEL` | 全 BGR 调色板与字体 |
| 绘制原语 | `alpha_rect` / `round_rect` / `put_centered` / `put_left` | 半透明矩形、圆角矩形、文本 |
| 手势美术 | `draw_gesture_art` | 在 AI 面板绘制手势图，缺图时退回矢量画 |
| 检测框 | `draw_detection_box` | 检测框、角标、置信度标签 |
| 布局合成 | `build_frame` 及 `_draw_*` | 合成 1280×720 画面 |
| 游戏状态 | `PHASE_*`、`fresh_state`、`get_winner` | 状态机与胜负判定 |
| 摄像头 | `get_camera` | 枚举设备并初始化 |
| 主循环 | 文件末尾 | 推理、输入、状态推进、显示 |

## 4. 游戏状态机

```text
input ──Enter 回合数──> playing ──SPACE 锁定──> countdown(1.5s)
   ^                        ^                        │
   │                        └──── result(3s) <──────┘
   │                                  │
   └──────── R 重开 ──────────── game_over
```

- `PHASE_INPUT`：输入比赛回合数（数字键 + Enter）。
- `PHASE_PLAYING`：实时检测，按 `SPACE` 锁定当前置信度最高的手势。
- `PHASE_COUNTDOWN`：1.5 秒倒计时，AI 同时随机出拳。
- `PHASE_RESULT`：展示 3 秒结果并计分。
- `PHASE_GAME_OVER`：显示胜负，按 `R` 重开。

状态字典由 `fresh_state(total_rounds, cam_idx)` 创建，字段包括分数、回合、最近出拳与计时器。

## 5. 界面布局

固定画布 1280×720：

- 左侧 `AI_PANEL_W = 400`：AI 出拳展示、AI 分数、回合动画。
- 右侧：摄像头画面 + 检测框。
- 中线：VS 徽章与双方分数。
- 顶栏：标题、FPS、摄像头编号、回合数。
- 底栏：检测读数与按键提示。

区域绘制拆分为 `_draw_top_bar`、`_draw_bottom_bar`、`_draw_ai_panel`、`_draw_vs_badge`、`_draw_*_overlay`。修改界面时定位到对应函数即可。

## 6. 检测流程

```python
results = model(raw_frame, stream=True, verbose=False)
for r in results:
    for box in r.boxes:
        x1, y1, x2, y2 = map(int, box.xyxy[0])
        conf = float(box.conf[0])
        cls  = int(box.cls[0])
        name = CLASS_NAMES[cls]
```

- `CLASS_NAMES = ["rock", "paper", "scissors"]` 的**顺序必须与训练时 `data.yaml` 的 `names` 完全一致**，否则标签会错位且不报错。
- 当前**没有置信度阈值**，所有检测框都会绘制与显示；背景物体容易被误识别。
- `best_det` 取置信度最高的检测，作为 `SPACE` 锁定的依据。

## 7. 关键常量

| 常量 | 值 | 说明 |
|---|---|---|
| `WIN_W, WIN_H` | 1280, 720 | 输出画布尺寸 |
| `AI_PANEL_W` | 400 | 左侧面板宽度，也是分隔线 x |
| `COUNTDOWN_TIME` | 1.5 | 锁定倒计时（秒） |
| `RESULT_TIME` | 3.0 | 结果展示时长（秒） |
| `GESTURE_IMAGES` | 运行时加载 | `images/{rock,paper,scissors}.png` |

## 8. 已知问题与改进点

1. **无置信度过滤**：建议在推理循环加入 `if conf < 0.5: continue`，并做成可调参数。
2. **原始帧过大**：摄像头 1280×720 直接送入模型，模型内部再缩放，存在多余开销；可先缩放到 640 宽。
3. **非 ASCII 标题**：`cv2.putText` 的 Hershey 字体不支持 `·`，标题会显示为 `??`，建议改用 `-` 或 `|`。
4. **无依赖锁定**：缺少 `requirements.txt`，torch/ultralytics 版本未固定。
5. **无测试**：所有验证依赖实际运行与人工观察。
6. **模型体积**：`model.pt` 约 16 MB 已纳入 git。

## 9. 从推理扩展到完整视觉流程

当前仓库只覆盖「推理」一环。完整链路与需要补充的内容：

```text
数据采集 → 标注与划分 → 迁移学习 → 训练调优 → 推理部署
```

1. **数据采集**：写脚本按 `rock/paper/scissors` 连拍保存，覆盖多背景、多光照、多角度，并采集负样本（无手势）。
2. **标注与划分**：使用 LabelImg / Roboflow / CVAT 画框，导出 YOLO 格式 `类别 cx cy w h`（归一化），划分 `train/val`。
3. **迁移学习**：`yolo detect train model=yolov8n.pt data=data.yaml epochs=100 imgsz=640`。
4. **训练调优**：关注 mAP50、Precision/Recall、混淆矩阵；按混淆对补难例，再调 `imgsz`、`lr0`、`batch`。
5. **推理部署**：调 `conf`/`iou` 阈值，必要时导出 ONNX 或 TensorRT 提速。

建议的学习顺序：先改推理阈值建立直觉 → 小数据跑通训练闭环 → 替换 `model.pt` 对比 → 扩数据调参 → 导出加速。

## 10. 排障

| 现象 | 排查方向 |
|---|---|
| 启动即退出，提示 No camera | 摄像头未连接，或设备索引不在 0–5 |
| 打开的是虚拟摄像头 | 按 `N` 切换到下一个设备 |
| 检测框乱跳 / 背景误检 | 模型缺置信度阈值或训练数据背景单一 |
| 标签与实际手势不符 | `CLASS_NAMES` 顺序与训练 `names` 不一致 |
| 标题出现 `??` | Hershey 字体不支持该符号，改用 ASCII |
| 模型加载失败 | 确认在仓库根目录运行，`model.pt` 存在 |

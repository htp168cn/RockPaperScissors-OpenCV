# AGENTS.md

## 项目概览

基于 OpenCV + YOLO 的实时「石头剪刀布」手势游戏。整个程序是单文件桌面应用，通过摄像头识别手势，与 AI 对手对战。

- 主程序：[app.py](file:///workspace/app.py)（约 800 行，包含全部逻辑与 UI 渲染）
- 模型：[model.pt](file:///workspace/model.pt)（16 MB，YOLO 权重，目标类别固定为 `rock` / `paper` / `scissors`）
- 图片资源：[images/](file:///workspace/images)（`rock.png`、`paper.png`、`scissors.png` 用于 AI 出拳展示）
- 说明文档：[README.md](file:///workspace/README.md)

## 运行方式

```bash
pip install opencv-python ultralytics numpy
python app.py
```

要求：必须有可用摄像头和图形桌面环境（使用 `cv2.imshow` 显示窗口）。无摄像头会直接 `exit(1)`，因此无法在无头/CI 环境中运行。

## 关键结构与约定

### 状态机（`PHASE_*` 常量，见 app.py 第 548-556 行）

```
input（输入回合数） → playing（等待出拳） → countdown（锁定倒计时 1.5s）
      → result（展示结果 3s） → playing（下一回合）
                              → game_over（比赛结束，按 R 重开）
```

状态字典由 `fresh_state()` 创建；UI 通过 `build_frame()` 合成 1280×720 画布。

### 布局常量（app.py 第 190-193 行）

- `WIN_W, WIN_H = 1280, 720`
- `AI_PANEL_W = 400`：左侧 AI 面板宽度，同时是分隔线 x 坐标
- 右侧为摄像头画面，只在 `AI_PANEL_W` 之后绘制

### 渲染约定

- 所有颜色集中在文件顶部 `C` 字典中，且**全部为 BGR**（OpenCV 格式），新增颜色请沿用该字典。
- 绘制辅助函数：`alpha_rect()`（半透明矩形）、`round_rect()`（圆角矩形）、`put_centered()` / `put_left()`（文本）。
- 各区域绘制拆分为 `_draw_*` 函数（top bar、bottom bar、AI panel、VS badge、各类 overlay），修改界面时定位到对应函数。
- 导入风格为 `import cv2` + `from ultralytics import YOLO`，无第三方 UI 框架，界面全部用 OpenCV 原语绘制。

### 检测流程（app.py 第 656-671 行）

1. `model(raw_frame)` 推理
2. 遍历 `r.boxes`，用 `CLASS_NAMES = ["rock", "paper", "scissors"]` 映射类别
3. `best_det` 取置信度最高的检测，按 `SPACE` 锁定出拳
4. 注意：当前**未设置置信度阈值**，所有检测框都会绘制

## 需要注意的坑

- **模块级副作用**：加载模型、打开摄像头、创建窗口、主循环都在模块顶层执行，`import app` 会立即尝试打开摄像头。不要把 `app.py` 当作库导入。
- **路径依赖当前工作目录**：`images/{g}.png` 是相对路径，必须在仓库根目录运行（`python app.py`）。
- **裸 `except: pass`**（第 68 行）：图片加载失败时静默忽略，随后退回矢量绘制。
- **无依赖锁定**：没有 `requirements.txt` / `pyproject.toml`，依赖版本未固定。
- **无测试**：仓库没有测试基础设施；验证改动需要实际运行并手动操作（或在有摄像头的机器上替换成视频源）。
- **`model.pt` 已纳入 git**（16 MB），提交时注意仓库体积。
- 摄像头枚举范围为 0-5，后端优先 `CAP_DSHOW`（Windows）；`N` 键切换摄像头。

## 修改建议

- 改动渲染逻辑优先复用现有 `_draw_*` 和绘制原语，保持视觉风格一致。
- 调整游戏规则/回合流程时，同步检查 `PHASE_*` 分支（主循环第 673-791 行）和对应 overlay 函数。
- 若新增依赖，建议补充 `requirements.txt`（当前缺失），并在 README 中更新安装说明。

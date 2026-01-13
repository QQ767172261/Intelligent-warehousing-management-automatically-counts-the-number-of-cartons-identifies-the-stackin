智能仓储管理	自动统计纸箱数量、识别堆叠状态、检测异常堆放

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/411014b061c04acbb8af8b6693e30584.png)

智慧化硬纸壳仓库堆叠纸箱检测与分割数据集
数据集共16000余张图像，共15GB数据量，采用coco格式标注，yolo格式，数据共分为两部分：
1.第一部分为真实仓库场景实拍，分辨率较高（3000*2000左右），共14GB数据量，7700余张图像。
2.第二部分为搜索引擎关键词提取，分辨率较低（640*640左右），共1GB数据量，8400余张图像。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ae251bc63da549c78c3faca73ce3f9f1.png)


---

### 📦 仓库堆叠纸箱检测与分割数据集 信息表

| **项目** | **详细信息** |
|---------|-------------|
| **数据集名称** | 仓库堆叠纸箱检测与分割数据集 |
| **任务类型** | 目标检测（Object Detection） + 实例分割（Instance Segmentation） |
| **总图像数量** | 16,000 余张（约 16,000 张） |
| **总数据量** | 约 **15 GB** |
| **标注格式** | - COCO 格式（`instances.json`）<br>- YOLO 格式（检测：`.txt`，分割：`polygons` 或 `segments`） |
| **数据划分** | 分为两个部分：**真实仓库实拍** 与 **补充数据集**（未明确说明，可为合成或模拟） |

---

### 📊 数据集详细构成（分两部分）

| **数据子集** | 第一部分：真实仓库场景实拍 | 第二部分：补充数据集（推测） |
|-------------|----------------------------|------------------------------|
| **图像数量** | **7,700 余张**（约 7,700 张） | **约 8,300 张**（16,000 - 7,700） |
| **数据量** | **14 GB** | **约 1 GB**（15 - 14） |
| **图像来源** | 真实仓库环境实拍 | 合成数据 / 模拟场景 / 公开数据增强 |
| **图像分辨率** | **约 3000 × 2000 像素**（高分辨率） | 分辨率未说明（可能较低或混合） |
| **场景特点** | - 多角度拍摄<br>- 不同光照条件（自然光、灯光）<br>- 纸箱堆叠形态多样（整齐/杂乱）<br>- 存在遮挡、变形、阴影等真实干扰 |
| **标注内容** | - 检测：边界框（Bounding Box）<br>- 分割：多边形掩码（Segmentation Mask）<br>- 类别：`cardboard_box`（纸箱） |
| **适用任务** | - 高精度检测与分割模型训练<br>- 工业级仓储自动化视觉系统 |
| **数据质量** | ✅ 高真实感、高挑战性、适合工业部署 |
| **使用建议** | 推荐作为主训练集，第二部分用于数据增强或验证 |

---

### 📁 作者推荐数据组织结构（COCO + YOLO 双格式）

```bash
warehouse_box_dataset/
├── images/
│   ├── real_warehouse/         # 第一部分：真实仓库图像
│   │   ├── img_000001.jpg
│   │   └── ...
│   └── synthetic/              # 第二部分：补充图像（可选命名）
│       ├── img_100001.jpg
│       └── ...
├── annotations/
│   └── instances.json          # COCO 格式标注文件（包含全部图像）
├── labels/
│   ├── real_warehouse/         # YOLO 检测标签（.txt）
│   └── synthetic/
├── segments/
│   ├── real_warehouse/         # YOLO 分割多边形坐标（可选）
│   └── synthetic/
├── dataset.yaml                # YOLO 配置文件
└── README.md
```

---

### 🧾 `dataset.yaml` 配置文件示例（YOLO 格式）

```yaml
# dataset.yaml
train: ./warehouse_box_dataset/images
val: ./warehouse_box_dataset/images  # 可根据需要划分训练/验证

# 类别数量
nc: 1

# 类别名称
names:
  - cardboard_box  # 纸箱
```

> ✅ 注：YOLOv8 支持实例分割任务，使用 `yolov8x-seg.pt` 等模型可直接训练。

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d36b6457478f4bb587118260bdde8f47.png)

### 📊 数据集统计摘要

| 统计项 | 数量/说明 |
|--------|----------|
| 总图像数 | ~16,000 张 |
| 总数据量 | 15 GB |
| 第一部分图像数 | ~7,700 张 |
| 第一部分数据量 | 14 GB |
| 平均每张图像大小 | ~1.82 MB（15GB / 16000） |
| 高分辨率图像占比 | ~48%（7,700 / 16,000） |
| 标注类型 | COCO 实例分割 + YOLO 检测/分割 |
| 主要类别 | `cardboard_box`（纸箱） |
| 是否包含遮挡 | ✅ 是（真实场景中常见） |
| 是否支持分割任务 | ✅ 是（COCO 多边形标注） |

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/94b3ef5943374c7db7a58efe71e76f18.png)

### ✅ 数据集核心优势

| 优势 | 说明 |
|------|------|
| ✅ **高分辨率真实数据** | 3000×2000 图像提供丰富细节，适合高精度检测与分割 |
| ✅ **大规模数据量** | 1.6万张图像，15GB，具备良好泛化能力 |
| ✅ **双格式标注** | 同时支持 COCO（通用）和 YOLO（轻量训练）生态 |
| ✅ **工业级场景** | 来自真实仓库，涵盖光照、遮挡、堆叠形态等复杂情况 |
| ✅ **支持分割任务** | 可用于像素级纸箱轮廓提取，适用于机器人抓取定位 |

---

### 🎯 典型应用场景

| 应用场景 | 功能实现 |
|--------|----------|
| **智能仓储管理** | 自动统计纸箱数量、识别堆叠状态、检测异常堆放 |
| **AGV/AMR 导航** | 辅助机器人避障与路径规划 |
| **无人仓视觉系统** | 实现全自动入库、分拣、盘点 |
| **安全监控** | 检测纸箱倒塌、通道堵塞等安全隐患 |
| **AR/VR 仓库仿真** | 提供真实数据用于虚拟环境构建 |



![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/beaa4bc1ceb5449d83bec6667fcb07bd.png)
 **“仓库堆叠纸箱检测与分割数据集”** 是一个大规模、高质量的数据集，适用于目标检测（Detection）和实例分割（Instance Segmentation）任务。

使用 **Ultralytics YOLOv8** 框架，
- 支持 **目标检测 + 实例分割 + 语义分割**
- 可直接加载 YOLO 格式数据
- 易于训练、推理、导出
- 支持多GPU训练，适合你的大体量数据（16000张，15GB）

---

## ✅ 一、任务说明

- **任务类型**：实例分割（Instance Segmentation）✅（推荐）或目标检测
- **输入**：高分辨率图像（约 3000×2000）
- **输出**：每张图中所有纸箱的边界框 + 像素级掩码（mask）
- **标签格式**：COCO（可用于转换） + YOLO（可直接用）
- **数据量**：7700+ 真实图像（14GB），其余为补充数据

---

## ✅ 二、环境准备（CUDA + Anaconda + 虚拟环境 + 依赖安装）

### 1. 检查 CUDA 驱动
```bash
nvidia-smi
```
确保 GPU 正常工作。

### 2. 安装 Anaconda
前往：https://www.anaconda.com/products/distribution

### 3. 创建虚拟环境
```bash
conda create -n warehouse_segmentation python=3.9
conda activate warehouse_segmentation
```

### 4. 安装依赖
```bash
# PyTorch (根据你的CUDA版本选择，这里以11.8为例)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# Ultralytics YOLOv8 (支持检测 + 分割)
pip install ultralytics

# 其他工具
pip install opencv-python matplotlib pycocotools tqdm
```

> ✅ 验证：
```python
import torch
print(torch.cuda.is_available())  # 应输出 True
```

---

## ✅ 三、数据结构与 `data.yaml` 配置

### 推荐使用 YOLO 格式进行训练（更高效）

#### 数据目录结构：
```
warehouse_dataset/
├── images/
│   ├── train/        # 6000+ 张
│   ├── val/          # 1000+ 张
│   └── test/         # 可选
├── labels/
│   ├── train/        # .txt 文件，每行: class_id x_center y_center w h (归一化)
│   ├── val/
│   └── test/
├── segments/
│   ├── train/        # 分割用：每个框对应多组 [x1,y1, x2,y2, ...] 归一化点坐标
│   └── val/
└── data.yaml
```

> ⚠️ 注意：
> - 如果你已有 YOLO 格式的 `labels/`，可直接使用。
> - 若只有 COCO JSON，需转换为 YOLO 分割格式（见下文脚本）。

---

### 创建 `data.yaml`
```yaml
# data.yaml
train: ./warehouse_dataset/images/train
val: ./warehouse_dataset/images/val
test: ./warehouse_dataset/images/test  # 可选

# 类别数量
nc: 1

# 类别名称
names: ['cardboard_box']
```

---

## ✅ 四、（可选）COCO → YOLO 格式转换脚本（用于分割任务）

如果你只有 COCO JSON 文件，需转换为 YOLO 分割格式：

```python
# coco2yolo_segments.py
import json
import os
from pathlib import Path

def coco_to_yolo_segments(coco_json, output_dir):
    with open(coco_json, 'r') as f:
        data = json.load(f)

    os.makedirs(output_dir, exist_ok=True)

    # 图像 id 到文件名映射
    img_id_to_name = {img['id']: img['file_name'] for img in data['images']}
    img_id_to_size = {img['id']: (img['width'], img['height']) for img in data['images']}

    # 处理每个标注
    for ann in data['annotations']:
        image_id = ann['image_id']
        img_name = img_id_to_name[image_id]
        img_w, img_h = img_id_to_size[image_id]
        seg_file = Path(output_dir) / f"{Path(img_name).stem}.txt"

        # 归一化多边形点
        segment = ann['segmentation'][0]  # 假设是单个多边形
        normalized = []
        for i in range(0, len(segment), 2):
            x = segment[i] / img_w
            y = segment[i+1] / img_h
            normalized.extend([x, y])

        # 写入 YOLO 格式：class_id x1 y1 x2 y2 ...
        with open(seg_file, 'a') as f:
            f.write(f"0 {' '.join(map(str, normalized))}\n")

# 使用示例
coco_to_yolo_segments(
    coco_json='path/to/instances_warehouse.json',
    output_dir='warehouse_dataset/segments/train'
)
```

> 📝 注意：YOLOv8 分割训练需使用 `segments/` 目录，而非 `labels/`。

---

## ✅ 五、训练代码（使用 YOLOv8-seg 实例分割模型）

```python
from ultralytics import YOLO
import torch

# 设置设备
device = 'cuda' if torch.cuda.is_available() else 'cpu'
print(f"Using device: {device}")

# 加载预训练的 YOLOv8 分割模型（推荐使用 v8m 或 v8l）
model = YOLO('yolov8m-seg.pt')  # 可选: yolov8n-seg.pt, yolov8s-seg.pt, yolov8l-seg.pt

# 开始训练（使用 segments 路径进行分割训练）
results = model.train(
    data='warehouse_dataset/data.yaml',
    task='segment',           # 任务类型：segment
    imgsz=640,                # 输入尺寸（可尝试 1280 提升小目标检测）
    epochs=100,               # 训练轮数
    batch=8,                  # 根据显存调整（8适合24GB显卡，16适合48GB）
    name='yolov8m_warehouse_seg',
    project='runs/warehouse',
    device=device,
    workers=8,                # 多线程加载
    optimizer='AdamW',
    lr0=0.001,
    patience=20,              # 早停
    save_period=10,
    exist_ok=True,
    augment=True,             # 数据增强
    close_mosaic=15,          # 最后15轮关闭 Mosaic
    amp=True                  # 混合精度训练（节省显存）
)

print("✅ 训练完成！")
```

> 📁 模型保存在：`runs/warehouse/yolov8m_warehouse_seg/`

---

## ✅ 六、推理代码（检测 + 分割）

```python
from ultralytics import YOLO

# 加载最佳模型
model = YOLO('runs/warehouse/yolov8m_warehouse_seg/weights/best.pt')

# 单图推理
results = model.predict(
    source='test_image.jpg',
    conf=0.3,
    iou=0.5,
    show=False,
    save=True,
    project='inference_output',
    name='seg_result',
    retina_masks=True  # 高清掩码
)

# 显示结果
for r in results:
    im_array = r.plot()  # 绘制框 + 掩码
    im = r.orig_img
    im = im_array if im_array is not None else im
    import cv2
    cv2.imshow('Segmentation Result', im)
    cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## ✅ 七、评估代码（验证集评估）

```python
from ultralytics import YOLO

model = YOLO('runs/warehouse/yolov8m_warehouse_seg/weights/best.pt')

metrics = model.val(
    data='warehouse_dataset/data.yaml',
    split='val',
    batch=8,
    imgsz=640,
    device='cuda',
    project='val_results',
    name='warehouse_seg_val'
)

print(f"mAP@0.5: {metrics.seg.map:.4f}")
print(f"mAP@0.5:0.95: {metrics.seg.map50_95:.4f}")
print(f"Mask mAP@0.5: {metrics.seg.map:.4f}")
print(f"Box mAP@0.5: {metrics.box.map:.4f}")
print(f"FPS: {metrics.speed['inference']:.2f}")
```

---

## ✅ 八、模型导出（用于部署）

```python
# 导出为 ONNX
model.export(format='onnx', dynamic=True, opset=13)

# 导出为 TensorRT（高性能）
# model.export(format='engine', device=0)

# 导出为 TorchScript
model.export(format='torchscript')
```

---

## ✅ 九、训练建议（针对你的数据）

| 问题 | 建议 |
|------|------|
| 图像分辨率高（3000×2000） | 使用 `imgsz=1280` 或 `640`，但可启用 `mosaic=1.0` 增强小目标 |
| 数据量大（16000张） | 使用 `batch=16~32` + 多GPU（`device=[0,1]`）加速 |
| 纸箱堆叠严重 | 启用 `augment=True`，增强遮挡模拟 |
| 显存不足 | 使用 `yolov8n-seg` 小模型或降低 `batch` |
| 需要高精度分割 | 使用 `yolov8l-seg` + `imgsz=1280` |

---

以上文字及代码仅供参考学习使用。

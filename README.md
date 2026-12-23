# Final Project：NumPy OpenCLIP 图文双向检索

## 项目介绍

本项目基于课程提供的 OpenCLIP ViT-B-32 学生框架，使用基础 NumPy
补全图像编码、文本编码、相似度和对称对比损失计算。

支持两个功能：

- 输入文字，从候选图库中检索最匹配的图片。
- 输入图片，从候选文本中检索最匹配的 caption 和 headline。

项目使用课程提供的已有模型权重进行推理，没有重新训练或微调模型。

## 项目结构

```text
FinalProject/
├── README.md
├── requirements.txt
├── .gitignore
├── Python_Final_Project/
│   ├── image_encoder.py
│   ├── text_encoder.py
│   ├── clip.py
│   ├── preprocess_image.py
│   ├── preprocess_text.py
│   ├── test.py
│   ├── openclip.npz
│   ├── data.csv
│   ├── demo_data/
│   └── README.md
├── logs/
└── report/
```

主要文件的作用：

| 文件 | 作用 |
| --- | --- |
| `image_encoder.py` | 图像分块、多头注意力、Transformer 和图像特征编码 |
| `text_encoder.py` | 因果 Transformer、EOT 池化和文本特征编码 |
| `clip.py` | 权重加载、图文相似度、对称对比损失和候选排序 |
| `preprocess_image.py` | 课程提供的图像预处理 |
| `preprocess_text.py` | 课程提供的文本预处理 |
| `test.py` | 课程提供的参考检查和检索入口 |
| `demo_data/` | 十对演示图文、测试案例和参考特征 |
| `logs/` | 本次实际运行的日志、导出结果及代码差异记录 |
| `report/` | 实验报告材料 |

## 补全范围

按课程要求完成九项任务，共 45 处步骤空缺：

- `image_encoder.py`：TODO-01 至 TODO-06。
- `text_encoder.py`：TODO-07。
- `clip.py`：TODO-08 至 TODO-09。

预处理、原始测试和课程说明使用老师提供的版本。
自己的项目说明保存在外层 README，不覆盖老师的 README。

## 运行环境

本次使用 macOS 和 Python 3.15.0 虚拟环境运行。
NumPy 和 Pillow 的具体版本记录在 `requirements.txt` 中。

在本仓库根目录创建环境并安装依赖：

```bash
python3.15 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## 权重和演示数据

从课程 Project 3 原始附件中取得 `openclip.npz`，放在：

```text
Python_Final_Project/openclip.npz
```

该文件应与 `test.py` 同级。大权重文件不加入普通 Git 提交。

默认演示需要 `Python_Final_Project/demo_data/` 中的图片、
`cases.json` 和 `reference.npz`，这些演示文件已保留在项目中。

## 运行方法

以下命令均在仓库根目录执行。

### 运行老师提供的检查

```bash
python Python_Final_Project/test.py --check
```

### 文字找图片

```bash
python Python_Final_Project/test.py --text "a panda relaxing"
```

### 图片找描述

```bash
python Python_Final_Project/test.py --image "Python_Final_Project/demo_data/images/n24_017ea726-ccc3-5ace-840d-11dac408bbea.jpg"
```

### 导出检索结果

```bash
python Python_Final_Project/test.py --text "a panda relaxing" --output logs/text_query
```

### 连续交互查询

```bash
python Python_Final_Project/test.py --interactive
```

按照提示输入文字或图片路径，输入 `q` 退出。

## 本次实际结果

| 检查项目 | 结果 |
| --- | --- |
| 三个补全源码的语法检查 | 通过 |
| 图像和文本特征 | 通过教师 FP32 参考比对 |
| 对称 CLIP 损失 | `1.2921942248535493e-05`，修正后通过原测试及独立双向损失检查 |
| 文字找图精选用例 | 5/5 通过 |
| 图片找文本精选用例 | 5/5 通过 |
| 自由文字查询 | `a panda relaxing` 返回成都熊猫图片 |
| 熊猫图片反向查询 | 返回对应的熊猫描述和成都旅游标题 |

图片查询返回的 caption：

> A panda relaxing at the Chengdu Research Base of Giant Panda Breeding.

返回的 headline：

> In Chengdu, Finding Peace in Parks and Heat in Cuisine

初次运行记录中的损失为 `1.2266243220615988e-05`。复核发现 TODO-09 最后的返回语句位于方向循环内部，只计算了一个方向。现已将该返回语句移出循环，修正后的结果见下列新日志。原日志作为真实调试记录保留，不覆盖为“修正后结果”。

本次运行证据：

- `logs/test_check_after_fix.log`（修正后的原测试输出）
- `logs/metrics_after_fix.json`（修正后特征误差与损失）
- `logs/loss_symmetry_check.json`（独立非对称样本检查）
- `logs/test_check.log`（修正前原始记录）
- `logs/text_query.log`
- `logs/image_query.log`
- `logs/text_query/text/results.json`
- `logs/image_query/image/results.json`
- `logs/code_changes.patch`

## 结果范围

默认候选库只有课程提供的十对精选图文。

10/10 表示这十个精选用例全部通过，不代表完整数据集准确率。
本次未进行模型训练，也未验证完整图库模式或数据重建流程。

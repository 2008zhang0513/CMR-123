# Chinese-CLIP 图文检索 —— 本机部署说明

- 项目目录：`D:\chinese-clip-retrieval`
- 部署日期：2026-11-27
- 机器：HONOR FMB-PM / Windows 11 (10.0.26200) / Intel 18 线程 / 无 NVIDIA GPU → **CPU 模式**

---

## 1. 日常使用（三条命令）

打开 PowerShell：

```powershell
cd D:\chinese-clip-retrieval
.\myvenv\Scripts\activate
python retrieval_demo.py
```

看到 `(myvenv)` 前缀即表示虚拟环境已激活。退出环境：`deactivate`

> 如果 PowerShell 报「禁止运行脚本」，二选一：
> - 用 CMD：`myvenv\Scripts\activate.bat`
> - 或执行一次：`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`（输入 Y 确认）

---

## 2. 目录结构（对应文档 Part 8）

```
D:\chinese-clip-retrieval\
├─ myvenv\                    # 虚拟环境（Python 3.12 + torch 2.15.0+cpu）
├─ checkpoints\
│  └─ clip_cn_vit-b-16.pt     # 预训练权重 718 MB（即文档中的 model 权重）
├─ sample_images\             # 测试图片：dog / cat / library / red_car
├─ cn_clip\                   # 模型与工具代码（仓库自带）
├─ retrieval_demo.py          # 本机示范脚本（文档 Part 9 的 retrieval_demo.py）
├─ retrieval_result.png       # 运行结果拼图（Top-4 + 相似度分数）
├─ demo_run.log               # 最近一次运行日志
├─ data\                      # 预留：MUGE 数据集
└─ README.md / setup.py ...   # 官方仓库文件
```

---

## 3. 文档 13 个 Part 的落实情况

| 文档步骤 | 实际做法 | 状态 |
|---|---|---|
| Part 1 安装 Python | 复用本机已有 Python 3.12.0（`D:\tools\python37\python.exe`），未重装 | 复用 |
| Part 1 Windows 方案 A（WSL） | 本机未装 WSL 发行版，安装需重启 → 采用文档给出的 **方案 B 原生 Windows** | 跳过 A |
| Part 2 建项目文件夹 | `D:\chinese-clip-retrieval` | 完成 |
| Part 3 获取项目代码 | 未安装 git（本机没有）→ 用文档 **Option 2 下载 ZIP** 解压到项目目录 | 完成 |
| Part 4 进入项目目录 | `cd D:\chinese-clip-retrieval` | 完成 |
| Part 5 虚拟环境 | `python -m venv myvenv`；`activate.bat` 与 `Activate.ps1` 均验证可用 | 完成 |
| Part 6 安装依赖 | `pip install torch torchvision numpy six pillow huggingface_hub tqdm ftfy regex lmdb`（清华镜像） | 完成 |
| Part 7 下载预训练模型 | ViT-B-16 权重 → `checkpoints\clip_cn_vit-b-16.pt`（718 MB） | 完成 |
| Part 8 目录结构 | 见上表（`checkpoints` / `sample_images` / `data` 均已建好） | 完成 |
| Part 9 运行系统 | `python retrieval_demo.py` 正常输出 Top-k 结果 | 完成 |
| Part 10 测试系统 | 4 条中文查询 Top-1 全部命中；图文双向检索均通过 | 完成 |
| Part 11 常用命令 | 见本说明第 1 节 | 完成 |
| Part 12 故障排查 | 已实际遇到并解决：脚本执行策略、hf_xet 下载失败（改用 Range 分块续传） | 记录 |
| Part 13 良好习惯 | 环境隔离 + 结果图/日志留存（`retrieval_result.png`、`demo_run.log`） | 完成 |

### 与本机环境有关的差异（如实记录）

1. **未安装 git** —— 因此走 ZIP 下载，而非 `git clone`。若以后要用 git，可 `winget install Git.Git`。
2. **未装 WSL** —— 安装 WSL 需要管理员权限 + 重启，故按文档「方案 B：原生 Windows」执行。
3. **模型文件名** —— 文档写的是 `pytorch_model.bin` + `config.json`（HuggingFace 格式）；
   而 `cn_clip` 代码实际加载的是 `clip_cn_vit-b-16.pt`。二者是同一套权重，本机保存的是代码需要的 `.pt`，
   直接 `load_from_name("ViT-B-16", download_root="./checkpoints")` 即可加载，无需 transformers。
4. **CPU 模式** —— `torch.cuda.is_available()` 为 `False`。4 张图片的检索在本机约 10 秒内完成；图片数量上千时建议换 GPU 机器。

---

## 4. 常见操作

**换成自己的图片**：把 jpg/png 放进 `sample_images\`，重跑脚本即可（旧的会自动一起参与排序）。

**改查询词**：直接命令行传入，不必改文件：

```powershell
python retrieval_demo.py "一只黑白相间的熊猫" "下雪的城市街道"
```

或编辑 `retrieval_demo.py` 顶部的 `DEFAULT_QUERIES`（文档 Part 9 步骤 2.1）。

**换更大的模型**（文档 Part 7 表格中的 ViT-H-14，约 2.5 GB）：
把 `load_from_name("ViT-B-16", ...)` 改成 `"ViT-H-14"`，并用同样方式下载
`chinese-clip-vit-huge-patch14` 的 `clip_cn_vit-h-14.pt` 到 `checkpoints\`。CPU 上会明显变慢。

**MUGE 数据集（文档 Part 9 步骤 2.4）**：数据放 `data\`，先用 `cn_clip/preprocess/build_lmdb_dataset.py`
把 tsv/jsonl 转成 LMDB，再跑评测脚本。此步未执行（需先下载数据集）。

---

## 5. 已验证的运行结果（`demo_run.log`）

| 中文查询 | Top-1 命中 | 分数 |
|---|---|---|
| 一只在草地上奔跑的狗 | dog.jpg | 0.4349 |
| 红色的小汽车 | red_car.jpg | 0.3677 |
| 学生在图书馆看书 | library.jpg | 0.3475 |
| 一只猫 | cat.jpg | 0.4393 |

反向检索（图 → 文）4 张图也全部匹配到正确描述，见 `retrieval_result.png`。

---

## 6. 在 Python 里查看运行结果

**方式一：查看上次运行记录（最快，不重新计算）**

```powershell
cd D:\chinese-clip-retrieval
.\myvenv\Scripts\activate
python check_results.py          # 打印日志 + 校验结果图
python check_results.py --show   # 顺便用系统看图程序打开 retrieval_result.png
```

**方式二：进交互模式自己算（变量都在）**

```powershell
python -i retrieval_demo.py
```

脚本跑完后会停在这个提示符 `>>>`，可直接操作结果：

```python
sims.shape                    # (4, 4) 的 文本×图片 相似度矩阵
sims.round(3)                 # 打印矩阵
queries                       # 查询词列表
[paths[i] for i in sims.argmax(axis=1)]   # 每条查询的 Top-1 图片
model.encode_text             # 拿到模型，可自己喂任意文本
```

输入 `exit()` 退出。

**方式三：直接跑，看控制台输出**

```powershell
python retrieval_demo.py "一只黑白相间的熊猫"
```

> 想要 Notebook 体验：仓库自带 `Chinese-CLIP-on-MUGE-Retrieval.ipynb`，
> 但本机虚拟环境里没有装 Jupyter。需要的话执行 `pip install jupyterlab`，再 `jupyter lab` 打开它。


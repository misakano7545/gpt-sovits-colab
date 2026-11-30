# gpt-sovits-colab

在 Google Colab 的 T4 上跑 [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) 官方仓库的 Gradio WebUI。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/misakano7545/gpt-sovits-colab/blob/main/gpt-sovits-colab.ipynb)

- `gpt-sovits-colab.ipynb` — 唯一文件，自包含（依赖清单、底模 sha256 都写在里面）。

## 用法

1. 点上面的 badge 直接在 Colab 打开（或下载后 `上传`）。
2. 菜单 `代码执行程序 → 更改运行时类型 → T4 GPU`。
3. **按 `Ctrl+Shift+P` → `Change runtime version` → 选 `26.07`**（Python 3.12.13）。Colab 默认运行时是 Python 3.13，
   `numpy<2.0` / `gradio<5` / `python_mecab_ko` 在 3.13 上没有预编译包，只能源码编译，最后 `python_mecab_ko` 会直接失败。
   这个设置不跨会话保留，每次新开都要设一次。
4. 从上往下跑 1→7。
5. 第 7 步会打印 `https://xxxx.gradio.live` 公网地址，手机电脑都能开。
6. 运行时被回收后 `/content` 清空，重跑整份 notebook 即可，已下好的包会校验后跳过。

## 做了什么

官方 notebook 用的是 condacolab（重建 Python 环境，容易把 Colab 运行时搞崩）。这里不用 conda，照 `install.sh` 的步骤换成 apt + pip：

| 步骤 | 对应 `install.sh` |
|---|---|
| ffmpeg 缺了才 apt 装，cmake 交给 pip 构建隔离 | conda 装 ffmpeg / cmake / gcc |
| torch 2.7.1+cu128 | `--device CU128` 那一支 |
| `requirements.txt` + `extra-req.txt` | `pip install -r` 两步 |
| 底模从 ModelScope 下 | `--source HF` 的两个 zip |
| nltk_data + open_jtalk 词典 | 脚本末尾两段 |

依赖清单只有三处改动：去掉 `--no-binary=opencc`、`gradio<5` 钉成 `==4.44.1`（配 `fastapi<0.116` / `starlette<0.42`）、显式钉 `torch==2.7.1`。

## 已知风险

- 首次 20–40 分钟；`pyopenjtalk`、`jieba_fast` 在 Linux 只有源码包，要编译（5–10 分钟，输出会停在 `Building wheel for pyopenjtalk`），不是卡死。失败就重跑第 3 步。
- 第 3 步会先 `pip uninstall torchvision`：Colab 自带的 torchvision 配的是别的 torch 版本，本仓库不用它。
- 底模 5.2 GB 走 ModelScope（官方 `install.sh` 同一来源），Colab 在境外可能偏慢。
- T4 16 GB：v2 / v2Pro 推理够用，v4 以上和大 batch 训练不建议。
- 不含 UVR5 分离权重和 ASR 模型，WebUI 里用到时它自己下。
- `tools/portable_runtime.py` 把 ffmpeg 路径写死成 `runtime/ffmpeg.exe`，第 6 步补了软链接（`api_v2.py` 输出 aac 要用）。

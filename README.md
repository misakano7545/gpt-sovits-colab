# gpt-sovits-colab

在 Google Colab 的 T4 上跑 [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) 官方仓库的 Gradio WebUI。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/misakano7545/gpt-sovits-colab/blob/main/gpt-sovits-colab.ipynb)

- `gpt-sovits-colab.ipynb` — 唯一文件，自包含（依赖清单、底模 sha256 都写在里面）。

## 用法

1. 点上面的 badge 直接在 Colab 打开（或下载后 `上传`）。
2. 菜单 `代码执行程序 → 更改运行时类型 → T4 GPU`，从上往下跑 1→7。
3. 第 7 步会打印 `https://xxxx.gradio.live` 公网地址，手机电脑都能开。
4. 运行时被回收后 `/content` 清空，重跑整份 notebook 即可，已下好的包会校验后跳过。

## 做了什么

官方 notebook 用的是 condacolab（重建 Python 环境，容易把 Colab 运行时搞崩）。这里不用 conda，照 `install.sh` 的步骤换成 apt + pip：

| 步骤 | 对应 `install.sh` |
|---|---|
| apt 装 ffmpeg / cmake / g++ | conda 装 ffmpeg / cmake / gcc |
| torch 2.7.1+cu128 | `--device CU128` 那一支 |
| `requirements.txt` + `extra-req.txt` | `pip install -r` 两步 |
| 底模从 ModelScope 下 | `--source HF` 的两个 zip |
| nltk_data + open_jtalk 词典 | 脚本末尾两段 |

依赖清单只有三处改动：去掉 `--no-binary=opencc`、`gradio<5` 钉成 `==4.44.1`（配 `fastapi<0.116` / `starlette<0.42`）、显式钉 `torch==2.7.1`。

## 已知风险

- 首次 20–40 分钟；`pyopenjtalk`、`jieba_fast` 在 Linux 只有源码包，要编译，慢是正常的。失败就重跑第 3 步。
- 底模 5.2 GB 走 ModelScope（官方 `install.sh` 同一来源），Colab 在境外可能偏慢。
- T4 16 GB：v2 / v2Pro 推理够用，v4 以上和大 batch 训练不建议。
- 不含 UVR5 分离权重和 ASR 模型，WebUI 里用到时它自己下。
- `tools/portable_runtime.py` 把 ffmpeg 路径写死成 `runtime/ffmpeg.exe`，第 6 步补了软链接（`api_v2.py` 输出 aac 要用）。

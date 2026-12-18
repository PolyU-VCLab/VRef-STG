<h1 align="center">🎯 VRef-STG<br><sub>Precise Spatio-Temporal Grounding with Visual Reference</sub></h1>

<p align="center"><b>Show the model who to look for. Ask when an event happens and where the target is.</b></p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.20330"><img src="https://img.shields.io/badge/arXiv-2612.20330-b31b1b.svg" alt="arXiv 2612.20330"></a>
  <a href="https://www.modelscope.cn/models/naptmn/VRef-STG-Qwen3-VL-8B"><img src="https://img.shields.io/badge/ModelScope-VRef--STG--8B-356AC3.svg" alt="VRef-STG-8B on ModelScope"></a>
  <a href="https://www.modelscope.cn/models/naptmn/VRef-STG-Qwen3.5-9B"><img src="https://img.shields.io/badge/ModelScope-VRef--STG--9B-087E83.svg" alt="VRef-STG-9B on ModelScope"></a>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.20330"><b>📄 Paper</b></a> ·
  <a href="https://polyu-vclab.github.io/VRef-STG/"><b>🌐 Project Page</b></a> ·
  <a href="https://polyu-vclab.github.io/VRef-STG/#demos"><b>🎬 Video Demos</b></a> ·
  <a href="https://www.modelscope.cn/datasets/naptmn/VRef-STG-55K"><b>📚 Training Data</b></a> ·
  <a href="https://www.modelscope.cn/datasets/naptmn/VRef-STG-Bench"><b>📊 Benchmark</b></a>
</p>

<p align="center">
  <a href="#results">Results</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#training">Training</a> ·
  <a href="#evaluation">Evaluation</a> ·
  <a href="#citation">Citation</a>
</p>

<p align="center">
  <a href="https://polyu-vclab.github.io/VRef-STG/#overview"><img src="docs/static/images/figure1-teaser.jpg" width="100%" alt="Two women match the same description at a coffee shop. A reference portrait identifies which woman to track as she picks up her coffee."></a>
</p>

Two women pick up coffee in the same video. Both have long, wavy brown hair. **Which one did you mean?**

**VRef-STG** pairs a reference image from outside the video with a text query. The model predicts **when** the event starts and ends and **where** the target is at both endpoints. If the target never performs the requested action, the model returns a no-match answer.

## Video examples

Select a reference image to play its clip, or [watch all four examples with the source timelines](https://polyu-vclab.github.io/VRef-STG/#demos).

<table align="center">
  <tr>
    <td align="center" width="200"><a href="https://polyu-vclab.github.io/VRef-STG/static/videos/case1.mp4"><img src="docs/static/images/case1-ref.jpg" height="128" alt="Man wearing a fur hat"><br>▶ Snowy campsite</a></td>
    <td align="center" width="200"><a href="https://polyu-vclab.github.io/VRef-STG/static/videos/case2.mp4"><img src="docs/static/images/case2-ref.jpg" height="128" alt="Sandcastle on a beach"><br>▶ Sandcastle</a></td>
    <td align="center" width="200"><a href="https://polyu-vclab.github.io/VRef-STG/static/videos/case3.mp4"><img src="docs/static/images/case3-ref.jpg" height="128" alt="Football player in a red jersey"><br>▶ Two red jerseys</a></td>
    <td align="center" width="200"><a href="https://polyu-vclab.github.io/VRef-STG/static/videos/case5.mp4"><img src="docs/static/images/case5-ref.jpg" height="128" alt="Woman in a pink sweater"><br>▶ Missing target</a></td>
  </tr>
</table>

In **Two red jerseys**, the query asks “When does the player in the reference image appear?” The image identifies the correct player at **129–132 s**. A caption describing his appearance leads to a different player at **25–29 s**.

## Method

<p align="center">
  <img src="docs/static/images/figure2-pipeline.jpg" width="100%" alt="Supervised fine-tuning on VRef-STG-55K, difficulty-aware sample selection, and reinforcement learning with verifiable rewards">
</p>

1. **Supervised fine-tuning (SFT)** teaches the model to localize events and recognize when a target is absent.
2. **Difficulty-aware selection** uses the SFT checkpoint to score samples offline. Each model family has its own fixed set of 12,000 samples.
3. **Reinforcement learning with verifiable rewards (RLVR)** uses [a joint reward](docs/static/images/figure3-reward.jpg) that weights box accuracy by temporal overlap. With zero temporal overlap, even a perfect box earns no spatial credit.

## Results

On **VRef-STG-Bench**, the 9B and 8B models rank first and second in Joint Grounding Score (JGS) in the paper. The 8B model achieves the highest mean endpoint IoU (52.72%).

| Model | Temporal IoU | Start IoU | End IoU | Avg IoU | Neg Acc | JGS | VRef Score |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| VRef-STG-8B | 51.90 | **51.04** | **54.39** | **52.72** | **100.00** | 29.37 | 45.14 |
| VRef-STG-9B | **54.87** | 48.53 | 54.18 | 51.35 | 99.69 | **30.57** | **47.58** |

The table reports percentages over valid predictions. For positive samples, `T` is temporal IoU and `B` is mean endpoint IoU. JGS averages `T × B`, and VRef Score averages `0.7 T + 0.3 T × B`. Neg Acc measures correct rejections on negative samples.

[Compare all models on VRef-STG-Bench](https://polyu-vclab.github.io/VRef-STG/#results) · [Explore frame budgets on OmniCompass-VL](https://polyu-vclab.github.io/VRef-STG/#omnicompass)

## Models and datasets

The checkpoints and datasets are hosted on ModelScope. The commands below use these paths relative to the repository root.

| Download | Contents | Local directory |
| :--- | :--- | :--- |
| [VRef-STG-8B](https://www.modelscope.cn/models/naptmn/VRef-STG-Qwen3-VL-8B) | Fine-tuned Qwen3-VL-8B | `../weights/qwen3/` |
| [VRef-STG-9B](https://www.modelscope.cn/models/naptmn/VRef-STG-Qwen3.5-9B) | Fine-tuned Qwen3.5-9B | `../weights/qwen35/` |
| [VRef-STG-55K](https://www.modelscope.cn/datasets/naptmn/VRef-STG-55K) | 54,844 samples (45,703 positive and 9,141 negative) | `../VRef-STG-55K/` |
| [VRef-STG-Bench](https://www.modelscope.cn/datasets/naptmn/VRef-STG-Bench) | 325 positive and 325 negative samples | `../VRef-Bench/` |

## Quick start

You only need **one checkpoint** to run the included example. Use Python 3.10 or newer for the ModelScope downloader. Keep the two model families in separate environments because they use different Transformers versions.

### 1. Install and download the 8B model

```bash
git clone https://github.com/PolyU-VCLab/VRef-STG.git
cd VRef-STG
python -m venv .venv-qwen3
source .venv-qwen3/bin/activate
python -m pip install -r requirements-qwen3.txt 'modelscope-hub>=0.7.2,<0.8'

python - <<'PY'
from modelscope_hub import HubApi
api = HubApi(endpoint="https://modelscope.cn")
api.download_repo("naptmn/VRef-STG-Qwen3-VL-8B", "model", local_dir="../weights/qwen3")
PY
```

<details>
<summary><b>Use the 9B model instead</b></summary>

In a fresh shell, run these commands from the repository root. Use `--model ../weights/qwen35` in the next step.

```bash
python -m venv .venv-qwen35
source .venv-qwen35/bin/activate
python -m pip install -r requirements-qwen35.txt 'modelscope-hub>=0.7.2,<0.8'

python - <<'PY'
from modelscope_hub import HubApi
api = HubApi(endpoint="https://modelscope.cn")
api.download_repo("naptmn/VRef-STG-Qwen3.5-9B", "model", local_dir="../weights/qwen35")
PY
```

</details>

### 2. Run a single query

```bash
python -m vref_stg.infer \
  --model ../weights/qwen3 \
  --video docs/static/videos/case1.mp4 \
  --reference-image docs/static/images/case1-ref.jpg \
  --query 'When does this man cross the snow to the white shelter and stop beside the sled?' \
  --output runs/case1.json
```

The demo clip speeds up parts of the original video and includes overlays. Use it to check your setup. Predicted timestamps refer to the edited clip. For benchmark scores, use the [evaluation data](#evaluation).

Open `runs/case1.json` to inspect `raw_prediction` and `final_answer`. A match contains two timestamps (`mm:ss.ff`) and two `bbox_2d` boxes with coordinates in `[0, 1000]`. The exact [no-match answer](TimeLens/training/vref/schema.py) is `No matching query target is present in the video.`

Inference and evaluation default to 2 FPS, 4–448 frames, BF16, eager attention, greedy decoding and up to 128 new tokens.

## Training

Download **VRef-STG-55K** from the repository root. The dataset includes both 12K RLVR selections under `selected/`.

```bash
python - <<'PY'
from modelscope_hub import HubApi
api = HubApi(endpoint="https://modelscope.cn")
api.download_repo("naptmn/VRef-STG-55K", "dataset", local_dir="../VRef-STG-55K")
PY
```

Pass the absolute path of your **base model** for SFT, then the **SFT checkpoint** for RLVR. Run the pair for your model family in its own environment.

```bash
# Qwen3-VL-8B · 8 GPUs for SFT, 16 for RLVR
MODEL_PATH=/path/to/Qwen3-VL-8B-Instruct bash scripts/train.sh qwen3 sft
MODEL_PATH=/path/to/qwen3-sft bash scripts/train.sh qwen3 rlvr

# Qwen3.5-9B · 16 GPUs for both stages
MODEL_PATH=/path/to/Qwen3.5-9B bash scripts/train.sh qwen35 sft
MODEL_PATH=/path/to/qwen35-sft bash scripts/train.sh qwen35 rlvr
```

<details>
<summary><b>Check a training stage on two GPUs with eight samples</b></summary>

```bash
MODEL_PATH=/path/to/Qwen3-VL-8B-Instruct CUDA_VISIBLE_DEVICES=0,1 \
  bash scripts/smoke_train.sh qwen3 sft
```

The same launcher accepts `qwen35 sft`, `qwen3 rlvr` and `qwen35 rlvr`. Use the corresponding SFT checkpoint for either RLVR check.

</details>

## Evaluation

Download **VRef-STG-Bench** into `../VRef-Bench/`, the directory expected by [the evaluation script](scripts/evaluate.sh).

```bash
python - <<'PY'
from modelscope_hub import HubApi
api = HubApi(endpoint="https://modelscope.cn")
api.download_repo("naptmn/VRef-STG-Bench", "dataset", local_dir="../VRef-Bench")
PY
```

Run **one** command in the environment for your checkpoint. The launcher uses two GPUs, checks the inputs and resumes existing prediction shards.

```bash
# 8B
MODEL_PATH=../weights/qwen3 MODEL_SLUG=qwen3_8b bash scripts/evaluate.sh

# 9B
MODEL_PATH=../weights/qwen35 MODEL_SLUG=qwen35_9b bash scripts/evaluate.sh
```

Find `REPORT.md`, `summary.json`, predictions and `failures.jsonl` in `runs/evaluations/<MODEL_SLUG>/`. To compare with the paper, use the **Contract-valid Positive Denominator** section of the report and convert the scores to percentages.

<details>
<summary><b>Verify both datasets against the release manifests</b></summary>

Once both datasets are present, run `python -m vref_stg.verify_data`. Add `--full-media` to check SHA-256 hashes for all media files.

```text
workspace/
├── VRef-STG/
├── VRef-STG-55K/
│   ├── train.jsonl
│   └── selected/
│       ├── qwen3.jsonl
│       └── qwen35.jsonl
├── VRef-Bench/
│   └── annotations/
│       ├── positive.jsonl
│       └── negative.jsonl
└── weights/
    ├── qwen3/
    └── qwen35/
```

</details>

## Repository layout

<details>
<summary><b>Browse the code and release files</b></summary>

| Path | Contents |
| :--- | :--- |
| [vref_stg/](vref_stg/) | Single-case inference, benchmark evaluation and dataset verification |
| [scripts/](scripts/) | Training, smoke tests and evaluation launchers |
| [Qwen3-VL/](Qwen3-VL/) · [Qwen3.5-SFT/](Qwen3.5-SFT/) | Supervised fine-tuning for the two model families |
| [TimeLens/](TimeLens/) | RLVR training, output validation and rewards |
| [manifests/](manifests/) · [checkpoints.json](checkpoints.json) | Dataset manifests, selection hashes and checkpoint identifiers |
| [tests/](tests/) | Joint reward and no-match tests |
| [docs/](docs/) | Project page, figures, reference images and demo clips |

</details>

## Citation

```bibtex
@article{wang2026vrefstg,
  title={VRef-STG: Precise Spatio-Temporal Grounding with Visual Reference},
  author={Wang, Zeqing and Wei, Xinyu and Liu, Xuyang and Wang, Shihao and Cen, Kangrui and Li, Bairui and Zhang, Lei},
  journal={arXiv preprint arXiv:2612.20330},
  year={2026},
  url={https://arxiv.org/abs/2612.20330}
}
```

## Acknowledgments and licenses

VRef-STG builds on [Qwen3-VL](Qwen3-VL/) and [TimeLens](TimeLens/). See the [repository license](LICENSE) for the original VRef-STG code. Upstream components retain their [licenses and notices](LICENSES/). Check the terms for model weights and media before redistributing them.

# VRef-STG project page

[Project page](https://polyu-vclab.github.io/VRef-STG/) · [Paper](https://arxiv.org/abs/2612.20330) · [Code and checkpoints](../README.md)

The project page runs from the `docs/` directory of [PolyU-VCLab/VRef-STG](https://github.com/PolyU-VCLab/VRef-STG) on GitHub Pages.

- [Video demos](https://polyu-vclab.github.io/VRef-STG/#demos) pair four reference images with clips and predictions on the original video timelines.
- [Benchmark results](https://polyu-vclab.github.io/VRef-STG/#results) compare models on VRef-STG-Bench.
- [OmniCompass-VL](https://polyu-vclab.github.io/VRef-STG/#omnicompass) shows how temporal and spatial grounding change with the frame budget.

## Preview locally

Run this command from the repository root, then open [http://localhost:8000/](http://localhost:8000/).

```bash
python3 -m http.server 8000 --directory docs
```

## Source files

| Path | Contents |
| :--- | :--- |
| [index.html](index.html) | Page content, styles, comparison tables, interactive charts and BibTeX |
| [static/js/index.js](static/js/index.js) | Page interactions |
| [static/images/](static/images/) | Paper figures, reference images and logos |
| [static/videos/](static/videos/) | Four edited demo clips and their posters |
| [.nojekyll](.nojekyll) | Serves the static site without Jekyll processing |

The clips speed up portions of the source videos. Keep the source-time mappings in sync with the clips when editing the demos.

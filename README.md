# reCAPTCHA Study

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey?logo=creativecommons&logoColor=white)](LICENSE)
[![Validate Dataset](https://github.com/ssivakorn/reCAPTCHA-study/actions/workflows/validate.yml/badge.svg)](https://github.com/ssivakorn/reCAPTCHA-study/actions/workflows/validate.yml)
![Challenges](https://img.shields.io/badge/reCAPTCHA-2000%20challenges-green?logo=google&logoColor=white)

This repository accompanies the paper **[Robot Visions: Breaking reCAPTCHA at Zero Cost and Zero Shot](https://arxiv.org/abs/2609.18518)**, published at the [29th Information Security Conference (ISC 2026)](https://isc2026.github.io/). This work was also presented at [Summercon 2026](https://legacy.summercon.org/category/summercon-2026/).

## Repository contents

- **`dataset/`**: 2,000 labeled Google reCAPTCHA visual challenges (1,362 Type A, 638 Type B), each with the instruction text, extracted keyword, tile images, and ground-truth labels. Also available on [Kaggle](https://www.kaggle.com/datasets/ssivakorn/recaptcha-challenge). See [Dataset Releases](#dataset-releases).
- **`reCAPTCHA-solver/SKILL.md`**: the natural-language classification prompt (Claude Code skill) used for the paper's prompt-only evaluation. See [Reproducibility](#reproducibility).
- **`scripts/`**: dataset validation (`validate.py`).
- **`images/`**: example challenge figures.

## Intended Use

These materials are published for research purposes, including CAPTCHA
robustness/security research, accessibility research, and academic study
of visual challenge design. They are not intended for use in building or
operating automated systems that solve reCAPTCHA challenges to defeat
bot-detection in production (e.g. account creation abuse, scraping,
spam). Such use is likely to violate Google's reCAPTCHA and general
Terms of Service regardless of this repository's license, and is outside
the intended use of this release.

## Challenge Types

### Type A: Independent Image Tiles
The user receives a 3×3 grid of nine independent tiles and must select
all tiles containing the target keyword. Type A has two sub-variants:
- **Static:** All matches must be identified in a single pass
- **Dynamic:** Correctly clicked tiles refresh with new images; the
  challenge loops until no matches remain

<p align="center">
  <img src="images/type_a_challenge.png" alt="Type A challenge example" width="400"><br>
  <em>Example Type A challenge: "Select all images with a fire hydrant", nine independent tiles, three containing hydrants.</em>
</p>

### Type B: Single Image Grid
The user receives a single photograph split into a 4×4 grid of 16 tiles
and must select all tiles containing the target keyword. All matches must
be identified in a single pass with no tile refresh.

<p align="center">
  <img src="images/type_b_challenge.png" alt="Type B challenge example" width="400"><br>
  <em>Example Type B challenge: "Select all squares with traffic lights", a single photo split into a 4×4 grid.</em>
</p>


## Dataset Releases

Folder names are collection timestamps, so the two sets can be told apart by date.

| Set | Folders | Type A | Type B | Total |
|-----|---------|--------|--------|-------|
| dataset-2026-12 | `2026-12-*` | 700 | 300 | 1,000 |
| Original (used in the paper) | `2026-04-*`, `2026-05-*` | 662 | 338 | 1,000 |
| **All** | | **1,362** | **638** | **2,000** |

To reproduce the paper's results, use only the original 1,000 challenges.

82 of those challenges have had their labels corrected since June 2026. The paper's CLIP and
OWLv2 results were measured before that. The earlier labels are in version 2 of the
[Kaggle dataset](https://www.kaggle.com/datasets/ssivakorn/recaptcha-challenge). Version 3 has the
original set with the corrected labels, and version 4 has all 2,000 challenges.

## Data Collection

**dataset-2026-12:** Challenges were collected in December 2026. Repeated challenges within this set were removed.

**Original set:** Challenges were collected by visiting real-world websites with Google
reCAPTCHA deployed, each time using a fresh browser session with no
prior browsing history or cookies. Collection took place in April and May 2026.

## Annotation

**dataset-2026-12:** A human annotator labeled each challenge in a custom
web interface. For some challenges, the interface pre-selected tiles suggested
by a model (CLIP for Type A, OWLv2 for Type B), which the annotator could
change. All 1,000 labels were then reviewed with an AI assistant, and the
annotator approved every correction before it was applied. Labels in this set
have not been checked against reCAPTCHA's own answers.

**Original set:** Each challenge was manually labeled by a human annotator using a custom
web interface. The annotator recorded which tiles constitute correct
answers based on the challenge instruction. Labels reflect strict
exact-match criteria consistent with reCAPTCHA's own acceptance standard.

## File Formats

### `info.json`
Each challenge folder contains an `info.json` file with the following fields:

```json
{
  "instruction": "Select all squares with\ntraffic lights\nIf there are none, click skip",
  "keyword": "traffic lights",
  "correct_answers": [1, 3, 5, 7]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `instruction` | string | Full instruction text shown to the user |
| `keyword` | string | Extracted target object keyword |
| `correct_answers` | list[int] | Zero-indexed tile indices that are correct answers |

### Tile Images
- **Type A:** 9 tiles (`tile_0.png` to `tile_8.png`), each an independent image
- **Type B:** 16 tiles (`tile_0.png` to `tile_15.png`), each a crop of `full_images.png`
- Tile indices follow left-to-right, top-to-bottom order

**Type A (3×3):**

```
| 0 | 1 | 2 |

| 3 | 4 | 5 |

| 6 | 7 | 8 |
```
**Type B (4×4):**

```
|  0 |  1 |  2 |  3 |

|  4 |  5 |  6 |  7 |

|  8 |  9 | 10 | 11 |

| 12 | 13 | 14 | 15 |
```

## Validation

`scripts/validate.py` checks every folder in `dataset/` against the schema documented above and runs automatically on every push via [GitHub Actions](.github/workflows/validate.yml). For each challenge it verifies:

- `info.json` is present and parses as valid JSON
- `instruction` and `keyword` are strings, and `correct_answers` is a list
- the tile file count is either 9 (Type A) or 16 (Type B)
- the tile files present exactly match `tile_0.png` ... `tile_N.png` for that count, with no gaps or extras
- every index in `correct_answers` is an integer within range for the folder's tile count

It does not validate image content (e.g. that a tile actually matches its label), only structural/schema correctness.

```
python3 scripts/validate.py
```

## Reproducibility

This dataset accompanies the paper *"Robot Visions: Breaking reCAPTCHA at Zero Cost and Zero Shot"* (ISC 2026).

[`reCAPTCHA-solver/SKILL.md`](reCAPTCHA-solver/SKILL.md) is the natural-language classification prompt (a Claude Code skill) used for the paper's prompt-only evaluation. It instructs a multimodal AI assistant to read each challenge's tiles and classify them for the target keyword. It contains no code and no browser automation, and it operates on the offline challenges in `dataset/`.

The paper reports these prompt-only results, measured on challenges from the original set with Claude Sonnet 5 via Claude Code:

| Type | Correct | Accuracy |
|------|---------|----------|
| Type A | 191 of 200 | 95.5% |
| Type B | 101 of 200 | 50.5% |

The prompt compares its answer with `correct_answers` when that field is present. To repeat this evaluation, remove `correct_answers` from each `info.json` first, as we did, and score the answers separately.

To limit misuse, the end-to-end online solver (which additionally automates browser interaction) and the solver source code are not released.

## Citation

If you use this dataset or prompt in your research, please cite our paper ([arXiv:2609.18518](https://arxiv.org/abs/2609.18518)):

```bibtex
@inproceedings{sivakorn2026robotvisions,
  title         = {Robot Visions: Breaking {reCAPTCHA} at Zero Cost and Zero Shot},
  author        = {Sivakorn, Suphannee and Gottlieb, Samantha},
  booktitle     = {Proceedings of the 29th Information Security Conference (ISC)},
  year          = {2026},
  eprint        = {2609.18518},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CR},
  url           = {https://arxiv.org/abs/2609.18518}
}
```

## License

Copyright (c) 2026. This dataset is released under [CC BY-NC 4.0](LICENSE) (Attribution-NonCommercial). You may share and adapt it with attribution, for non-commercial purposes only.

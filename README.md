# MarineWildlifeTracking

A computer vision model that helps researchers identify marine wildlife, starting with sea otters, in drone images.

## Quickstart

Requires Python 3.11 and Git.

```bash
git clone https://github.com/johnbon301/MarineWildlifeTracking.git
cd MarineWildlifeTracking
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows (Command Prompt)
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and run the tests:

```bash
pip install -r requirements.txt
python -m pytest
```

Expected result: `7 passed`.

## Running the Detection Pipeline (Google Colab)

Model training and detection run in Google Colab on a GPU runtime (see `docs/DESIGN.md` §3.4 and §9). You need a Google account and access to the team's Roboflow project (`aerial-otter-imagery`). Ask Connor for access, because the images are private PNNL data.

1. Open the notebook in Colab:
   [notebook/Tiling/SeaOtterTiling.ipynb](https://colab.research.google.com/github/johnbon301/MarineWildlifeTracking/blob/main/notebook/Tiling/SeaOtterTiling.ipynb)
2. Select **Runtime → Change runtime type → GPU**.
3. Open the **Secrets** panel (key icon in the left sidebar), add a secret named `ROBOFLOW_API_KEY` with your Roboflow API key, and enable notebook access. Never paste the key into a cell.
4. Select **Runtime → Run all**. The first cell installs the dependencies, so a fresh runtime works.

Results to `runs/detect/`: weights (`weights/best.pt`), `results.csv`, and precision-recall curves.

**Try it on sample data first.** Before a full training run, set `epochs` to a small number (for example 3) and confirm that the notebook runs top to bottom. Every pipeline change is checked this way before it is run on the full dataset.

## Testing and CI

- Tests live in `tests/` and run with `python -m pytest`. They check known values for COCO loading, per-class box counts, COCO-to-YOLO box conversion, IoU, and precision/recall/F1, so a test fails if any of these calculations changes.
- GitHub Actions (`.github/workflows/ci.yml`) runs the tests on every pull request and on every push to `main`.
- `main` is protected: changes merge only through a pull request with one approving review from a teammate who did not write the change, and only after the CI `test` check passes. See `CONTRIBUTING.md`.
- The Colab notebooks are not run in CI because they need a GPU and private data. They are checked with the sample run described above.

## Rollback

- **Code or docs:** open the merged pull request on GitHub and click **Revert**. This creates a new pull request that undoes the change, and it goes through the same review and CI as any other change. Nobody force-pushes or commits directly to `main`.
- **Model or dataset:** To return to an earlier model, check out that commit, re-run the notebook with the recorded dataset version, or reload that run's saved weights from where you placed the weights at.
- **Leaked secret:** revoke and regenerate the key in Roboflow right away, then remove it from the code in a pull request. Removing it from the code alone is not enough, because the old key remains in the Git history.

## Project Structure

```
marine_tracking/
  annotations.py   Load Roboflow COCO annotations, count boxes per class, convert to YOLO format
  metrics.py       Compare annotation sets (IoU, precision, recall, F1)
notebook/
  Tiling/          Colab notebook: SAHI tiling + YOLO26 training pipeline
tests/             Automated tests, run in CI on every pull request
docs/              Requirements, design, risk register, and RFCs
```

## Project Status

- Done: annotation comparison module with tests in CI; tiling training pipeline in Colab.
- In progress: detection and evaluation on the held-out test set (tiling pipeline) and the whole-image rescaling pipeline for comparison.
- Planned: object tracking across video frames (see `docs/REQUIREMENTS.md` FR-2).

Annotated images, full annotation files, and model weights are private partner data and are not stored in this repository.

## Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Technical Design](docs/DESIGN.md)
- [Risk Register](docs/RISK.md)
- [Contributing](CONTRIBUTING.md)
- [AI Agent Instructions](AGENTS.md)

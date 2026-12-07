# Risk Register — Marine Wildlife Tracking

Each risk has a stable ID, an owner, a mitigation, a trigger, and a current status. Risks that depend on someone outside the team record who was asked and when, or the date by which we will ask. The ranked list at the end shows which risks we address first.

Last reviewed: 12/04/2026

### R-1 Technical — Downscaling shrinks otters below what the model can detect

> **Type:** Technical · **Likelihood / impact:** Medium / High · **Owner:** Conner, Alex

The otters are only a few pixels wide in the full-resolution drone stills (4000×3000 to 5464×3640). If whole images are resized to YOLO's 640 px input, each otter shrinks to a pixel or two and recall will suffer.

**Mitigation:** Compare two pipelines on the same Roboflow dataset version and held-out test set: SAHI tiling (640 px tiles from the full-resolution image) and whole-image rescaling. Measure typical otter size in pixels on 20 images. Choose the pipeline with higher recall at the precision target in `docs/REQUIREMENTS.md` §5.

**Trigger:** The tiling vs. rescaling comparison is not finished by 1/1/26.

**Status:** In progress. The tiling pipeline is in `notebook/Tiling/`; the rescaling pipeline is in progress.

### R-2 Technical — Annotators apply different labeling rules

> **Type:** Technical · **Likelihood / impact:** Medium / Medium · **Owner:** Conner, Alex

If annotation methods and styling are inconsistent between team members, the model learns from messy and inconsistent data.

**Mitigation:** Follow and complete the labeling guide provided by our project partner. Measure agreement by having two teammates label the same 20 images and comparing them with `marine_tracking/metrics.py`.

**Trigger:** No agreed annotation guide by end of Sprint 2, or agreement between two annotators is below F1 threshold.

**Status:** Guide agreed on 11/18/26.

### R-3 Technical — The model overfits the training flights

> **Type:** Technical · **Likelihood / impact:** Medium / High · **Owner:** Jonathan

The model may memorize the lighting, water, and backgrounds from the flights it trains on. It will score well on our images but miss otters on new images or footage from the project partner.

**Mitigation:** Hold out one full flight the model never trains on. Use augmentation (brightness, blur, flips, rotations) and compare training and validation mAP after each run.

**Trigger:** Validation mAP50 is more than 10 percentage points below training mAP50.

**Status:** Monitoring. Rotations and flips are in the tiling notebook; the first comparison is due after the baseline run.

### R-4 Technical — Lowering the confidence threshold inflates the otter count

> **Type:** Technical · **Likelihood / impact:** Medium / High · **Owner:** Jonathan

To catch more of the small otters, we may lower the confidence threshold. The model will then count kelp, rocks, seals, birds, and sun glare as otters, and the final count will be too high.

**Mitigation:** Pick the threshold from the precision-recall curve on the validation set. Keep negative images with kelp and glare in training. Hand-check false positives on 20 images.

**Trigger:** Precision drops below 0.8 at the chosen threshold (the target in `docs/REQUIREMENTS.md` §5).

**Status:** Not yet triggered; no threshold has been chosen.

### R-5 Technical — Frames from the same flight leak across data splits

> **Type:** Technical · **Likelihood / impact:** Medium / High · **Owner:** Jonathan

Many frames come from the same flight and look almost the same. If we split them at random, the same otters show up in both train and test, and our scores will look better than they really are.

**Mitigation:** Split the data by flight or by date, not by single image. Keep one whole flight as the test set only.

**Trigger:** Split method not agreed on before training on the first labeled batch.

**Status:** Agreed on 11/20/26: still open.

### R-6 Deployment — No agreed place for a PNNL researcher to repeat the run

> **Type:** Deployment · **Likelihood / impact:** Medium / High · **Owner:** Cash

The team runs the pipeline in Google Colab (`docs/DESIGN.md` §3.4 and §9). If PNNL cannot use Colab, or cannot access the Roboflow dataset from it, we could have a working pipeline that no PNNL researcher can repeat.

**External prerequisite:** PNNL confirms that Colab is an acceptable place to run the pipeline and that a researcher can access the dataset. Asked: Cash asked Marg Daly on date. Answer: pending.

**Mitigation:** Record the agreement in the production target paragraph of `docs/DESIGN.md`. Name the person outside the team who will run the sample notebook, and have them run it before Checkpoint 3.

**Trigger:** No answer from PNNL by 3/17/27, or the person expected to run the sample cannot access the notebook or dataset.

**Status:** Open.

### R-7 Data access — Sample images may have limits on where we can use them

> **Type:** Data access · **Likelihood / impact:** Medium / High · **Owner:** Cash

We need a small set of images that someone can use to check the detector. The images we use for annotation may have different sharing permissions than the images we can include in a GitHub test or show in a demo. If we assume the same permissions apply everywhere, we may have to replace the sample just before a checkpoint.

**External prerequisite:** PNNL says which images we can use, where we can store them, and whether we can share outputs that show the original image. Asked: Cash asked Marg Daly on 11/30/26. Answer: received on 11/30/26.

**Mitigation:** Record the answer here. Use synthetic data in public CI (as the current tests do) until we have an agreement.

**Trigger:** We select a real image for a checkpoint, demo, or test and cannot point to an agreement that covers its intended use.

**Status:** Closed.

### R-8 Team workflow — A training run cannot be traced to its annotation export

> **Type:** Team workflow · **Likelihood / impact:** Medium / High · **Owner:** Conner

We're adding annotations in batches while teammates are testing models. If a label is corrected in Roboflow after a training run, the latest export may differ from the one used for that run. We could spend time investigating a change in model performance without realizing we also changed the labels.

**Mitigation:** Pin the Roboflow dataset version in each notebook instead of exporting the latest labels. Before training, record the dataset version, class list, and train/validation/test split alongside the run, and link the issue where the batch was reviewed.

**Trigger:** A teammate reviewing a model run cannot identify the exact annotation export and split used to train it.

**Status:** Open. The tiling notebook currently exports by search query rather than a pinned version; fix tracked in issues.

## Risk Priority

Rank 1 is the risk we address first. R-1 through R-11 are stable IDs, so we can change the priority order without breaking references in sprint notes.

| Rank | Risk | Owner | Status |
| --- | --- | --- | --- |
| 2 | R-6 — No agreed place for PNNL to repeat the run | Cash | open |
| 3 | R-7 — Sample-use permissions are unclear | Cash | Open |
| 4 | R-9 — A training run cannot be traced to its annotation export | Conner | Open |
| 5 | R-5 — Frames from the same flight leak across data splits | Jonathan | Closed |
| 6 | R-1 — Downscaling shrinks otters below what the model can detect | Conner, Alex | In progress |
| 7 | R-8 — A dependency change breaks the working YOLO baseline | Alex | Monitoring |
| 8 | R-2 — Annotators apply different labeling rules | Conner, Alex | Open |
| 9 | R-3 — The model overfits the training flights | Jonathan | Monitoring |
| 10 | R-4 — Lowering the confidence threshold inflates the otter count | Jonathan | Not triggered |

# Selective Region-of-Interest Super-Resolution in UAV Search and Rescue

**Domain:** AI for Geospatial Intelligence & Disaster Management  
**Dataset:** HERIDAL (`1,600` images at `3000×4000`, single-class: `human`)

---

## Overview
High-altitude UAV search-and-rescue imagery shrinks human targets to tiny, blurry footprints (`~16.5 × 16.5 px` at `4×` altitude), causing standard real-time detectors to miss victims (**low recall**) or flag rocks as humans (**high false positives**). Upscaling the entire frame increases pixels by up to `16×` and causes severe latency.

**Our Solution:** Apply `4×` Super-Resolution *selectively* only to small, ambiguous Region-of-Interest (ROI) patches:
1. **Stage 1 (`YOLOv11-nano`):** Fast triage scan (`conf = 0.05`). Accepts high-confidence hits (`> 0.65`), discards background (`< 0.05`), and crops up to `K = 8` small ambiguous patches (`48×48` LR).
2. **Stage 2 (`SPAN` / `ShuffleMixer`):** Upscales only those `48×48` patches `4×` to `192×192`, trained with **L1 + Sobel Edge + Detector Feature Loss**.
3. **Stage 3 (`YOLOv11-small`):** Verifies upscaled `192×192` patches to reject false-positive rocks, maps boxes back to global coordinates, and merges via **Weighted Box Fusion (WBF)**.

---

## Dataset Splits & Specs (Phase 1 Completed)
* **Scene Split:** `1,124` Train (`2,336` humans) | `313` Valid (`544` humans) | `163` Test (`314` humans)
* **Degradations (`Motion Blur → Area Downsample → JPEG`):**
  * `2×` (`1500×2000`): `blur_k = 3`, `JPEG Q = 80`
  * `4×` (`750×1000` — **Primary**): `blur_k = 5`, `JPEG Q = 75`
  * `8×` (`375×500` — **Stress Test**): `blur_k = 7`, `JPEG Q = 70`
* **Extracted Patches (`Train` & `Valid` only):**
  * **SR Pairs (`48×48 LR` / `192×192 HR`, `.png`):** `2,336` Train, `544` Valid (`±20 px` HR jitter)
  * **Verifier (`192×192`, `JPEG Q = 95`):** `2,336` Pos / `2,202` Hard-Neg (Train); `544` Pos / `533` Hard-Neg (Valid)

![Altitude Degradation Comparison](results/altitude_comparison_check.png)
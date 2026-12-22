# CS453 - Individual AI Project: After-Hours Cleaning Robot

**Name:** إنتصار محمد معيتيق
**Student ID:** 09225030
**Project:** After-Hours Cleaning Robot

| Phase | Notebook | Data / variant |
|---|---|---|
| 1 - Search agent | `project.ipynb` | Variant 1, closed road ('B', 'E'), room to clean: F |
| 2 - Prepare mission data | `phase2_data.ipynb` | Supplied 100-mission synthetic data, fixed 70/15/15 split |
| 3 - Delay predictor | `phase3_classifier.ipynb` | Data version A (generated from my ID), fixed 360/120/120 split |

Commit links:
- Phase 1 final commit: https://github.com/m09225030-blip/cs453-ai-project/commit/e9bc1ea138a5a3538ec31bc924f3d6cdf593e808
- Phase 2 final commit: https://github.com/m09225030-blip/cs453-ai-project/commit/05a1fb0f97c5e88b155669b05a873657fb94486a
- Phase 3 final commit: https://github.com/m09225030-blip/cs453-ai-project/commit/05a1fb0f97c5e88b155669b05a873657fb94486a

## What each notebook does

- **Phase 1 (`project.ipynb`)**: PEAS, state representation, a simulator for the cleaning robot, BFS and A* to find the shortest route to the assigned room, then the `clean` action.
- **Phase 2 (`phase2_data.ipynb`)**: defines the prediction task (will a cleaning mission be delayed?), inspects the training records, prepares a copy of the data (removes the exact duplicate, normalizes `busy_period`, turns impossible values into missing values), runs the supplied fixed split and draws one training-only chart.
- **Phase 3 (`phase3_classifier.ipynb`)**: reuses my Phase 2 preparation function, builds a constant-"no" baseline, a depth-1 decision tree and a K=5 KNN, compares four candidates on validation (Tree depth=1, Tree depth=3, KNN K=1, KNN K=5), picks the best by validation accuracy, and tries three cleaning missions I designed plus one single-input experiment. The reserved test rows are never used.

## Files

- `project.ipynb`, `phase2_data.ipynb`, `phase3_classifier.ipynb` - the notebooks, saved with their outputs.
- `README.md` - this file.

## Dependencies

Python 3 with pandas, NumPy, matplotlib and scikit-learn (all already installed in Google Colab). No GPU, API key or extra installation.

## How to run (Google Colab)

1. Open the notebook in Colab (File > Open notebook > GitHub, choose my repository).
2. `project.ipynb` and `phase3_classifier.ipynb` already contain my ID `09225030` in the cell that says `STUDENT_ID`. `phase2_data.ipynb` does not need an ID.
3. Choose **Runtime > Restart session and run all**.
4. Check the outputs:
   - Phase 1: BFS and A* print the route `S -> A -> C -> F` and `Task complete: True`.
   - Phase 2: 100 prepared missions, split 70/15/15 with no ID overlap, and the training chart (no 34, yes 36).
   - Phase 3: "Your generated data version: A", the comparison table, the selected predictor (Tree depth=1) and the mission predictions. No cell prints "PENDING".

Phase 2 and Phase 3 read the supplied CSV files from the instructor's public starter repository or use the copies embedded in the notebook, so no uploads are needed.

## Sources and AI assistance

Maps, variant helper, heuristic tables, data files, split helpers and notebook set-up cells are supplied by the CS453 course starter and used as provided. The simulator, BFS, A*, `prepare_data`, the classifier pipelines, comparison loop and mission experiments were written for this project. I used an AI assistant (Claude) to help write and explain parts of the work and I checked it by running every notebook from a fresh start and testing the edge cases; details are in the last section of each notebook.

# Style, Not Anatomy: BRISC 2025 brain tumor MRI classification

Code for the AIRE410 Deep Learning project (Abu Dhabi University, Al Ain Campus, Fall 2026), supervised by Dr. Sajid Gul Khawaja.

Authors: Shahd Abughanam and Tala.

The paper is available from the authors on request.

## What the study shows
- A ConvNeXt-Tiny classifier reaches 98.57% on the BRISC 2025 test set but 80.73% on 2,498 BDNeuro-MRI images that are not in BRISC.
- Tumor-erasing tests and an image-statistics probe show that BRISC classes carry an image-style shortcut.
- Mask-guided training raises BRISC accuracy (99.23%) but lowers BDNeuro accuracy (78.08%).
- Intensity standardization with random style augmentation (model E1) raises BDNeuro accuracy to 85.33% with no loss on BRISC (98.60%). The ablation F shows that the style randomization is the active part.

All numbers are means of three seeds. Model choices used the validation set only; each test set was scored once.

## Notebooks (TensorFlow/Keras, Google Colab, T4 GPU)
| File | Stage | Content |
|---|---|---|
| `notebooks/1_stage1_model_comparison.ipynb` | 1 | Pretrained backbones with one shared head and training protocol |
| `notebooks/2_stage2_recipe_search.ipynb` | 2 | Hybrid ConvNeXt-Tiny + attention, augmentation, learning-rate and dropout runs |
| `notebooks/2b_near_duplicate_checks.ipynb` | 2 | Difference-hash near-duplicate audit, duplicate-free test subset |
| `notebooks/3_sealed_final_test.ipynb` | 3 | Sealed test on BRISC (1,000 and 865) and BDNeuro (2,498) |
| `notebooks/4_stage4_diagnosis_and_remedies.ipynb` | 4 | Steps A-F, planes, rotation, cost, Optuna (saved with outputs) |
| `notebooks/5_dashboard_gradio.ipynb` | 5 | Gradio user interface for the E1 and baseline models |

The notebooks expect a Google Drive folder `brisc/` with the BRISC archive, `splits.csv`, `bdneuro_external.csv` and the trained models. Run the cells in order.

## Dashboards (open in the browser)
- [Project pipeline](https://warmsunnywolf.github.io/AIRE410-BRISC-Style-Shortcut/dashboards/project_pipeline.html): the six project stages.
- [Stage 2 code stepper](https://warmsunnywolf.github.io/AIRE410-BRISC-Style-Shortcut/dashboards/stage2_code_stepper.html): Stage 2 cells explained step by step.
- [Stage 3 and 4 stepper](https://warmsunnywolf.github.io/AIRE410-BRISC-Style-Shortcut/dashboards/stage3_4_stepper.html): Stage 3 and Stage 4 cells and results.

## Data
- BRISC 2025: Fateh et al., Scientific Data 13, 361 (2026), doi:10.1038/s41597-026-06753-y.
- BDNeuro-MRI: Mendeley Data, doi:10.17632/zwr4ntf94j.7 (CC BY 4.0).
- PitMRI: Pandit et al., figshare, doi:10.6084/m9.figshare.27894084.v1 (CC BY 4.0).

The datasets and trained weights are not included here because of their size. They are available from the authors on request.

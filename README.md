# SnookerClothAI

MSc research project investigating unsupervised anomaly detection on snooker table cloth, using PatchCore, Gabor texture filtering and hybrid score/spatial fusion. The notebooks document the experimental progression, including difficult harmless negatives, localisation, operational threshold trade-offs, synthetic training and reproducibility.

## Experiment notebooks

- [Experiment 6 Real Damage Intake Voice Aligned](Experiment_6_Real_Damage_Intake_Voice_Aligned.ipynb)
- [Experiment 7 Robustness Difficult Negatives](Experiment_7_Robustness_Difficult_Negatives.ipynb)
- [Experiment 8 PatchCore v2B Discrimination Analysis](Experiment_8_PatchCore_v2B_Discrimination_Analysis.ipynb)
- [Experiment 9 Standalone Gabor Detector Documentation Corrected](Experiment_9_Standalone_Gabor_Detector_Documentation_Corrected.ipynb)
- [Experiment 10 PatchCore Gabor Fusion Documentation Corrected](Experiment_10_PatchCore_Gabor_Fusion_Documentation_Corrected.ipynb)
- [Experiment 11 Damage Robustness Documentation Corrected](Experiment_11_Damage_Robustness_Documentation_Corrected.ipynb)
- [Experiment 12 Spatial Fusion Clean](Experiment_12_Spatial_Fusion_Clean.ipynb)
- [Experiment 13 Quantitative Localisation Voice Aligned](Experiment_13_Quantitative_Localisation_Voice_Aligned.ipynb)
- [Experiment 14 Fusion Robustness and Scaling Sensitivity](Experiment_14_Fusion_Robustness_and_Scaling_Sensitivity.ipynb)
- [Experiment 15 Operational Detection Performance](Experiment_15_Operational_Detection_Performance.ipynb)
- [Experiment 16 Full Threshold Tradeoff Analysis](Experiment_16_Full_Threshold_Tradeoff_Analysis.ipynb)
- [Experiment 18 Additional Comparison 4 Damage vs 72 Harmless](Experiment_18_Additional_Comparison_4_Damage_vs_72_Harmless.ipynb)
- [Experiment 18 Completed Documented](Experiment_18_Completed_Documented.ipynb)
- [Experiment 18 Followup Original Gabor Hybrid](Experiment_18_Followup_Original_Gabor_Hybrid.ipynb)
- [Experiment 18 Original Gabor Followup Completed Documented](Experiment_18_Original_Gabor_Followup_Completed_Documented.ipynb)
- [Experiment 18 Synthetic Normal Training PatchCore Gabor Fusion FIXED](Experiment_18_Synthetic_Normal_Training_PatchCore_Gabor_Fusion_FIXED.ipynb)
- [Experiment 19 Controlled Synthetic Normal Augmentation](Experiment_19_Controlled_Synthetic_Normal_Augmentation.ipynb)
- [Experiment 20 Reproducibility and Random Seed Sensitivity](Experiment_20_Reproducibility_and_Random_Seed_Sensitivity.ipynb)
- [Final Project Audit Dataset Integrity and Methodology](Final_Project_Audit_Dataset_Integrity_and_Methodology.ipynb)

This initial publication includes the 19 notebooks supplied for upload: Experiments 6–16, 18–20, the Experiment 18 variants/follow-ups and the final audit. Experiments 1–5 and 17 are not included in this initial set.

## Running the notebooks

Clone the repository and start Jupyter from the repository root. The notebooks expect the original project layout, including `data/` and `results/` and, where applicable, earlier experiment CSVs, annotation masks and trained PatchCore checkpoints. These dependencies are not distributed here. Some stages require manually reviewed labels or interactive annotations. Do not assume that every notebook can be run end to end without those prerequisites.

The Python stack includes Anomalib, PyTorch, TorchVision, Lightning, NumPy, pandas, scikit-learn, SciPy, Matplotlib, Pillow, OpenCV, IPython/Jupyter, ipywidgets and Gradio; some interactive stages also use Tkinter. Match package versions to the original research environment where available.

## Publication notes

The notebook sources are adapted from the supplied research copies. Personal absolute project paths were replaced with the repository working directory; stored cell outputs and execution counts were cleared to avoid publishing embedded photographs and local paths. In Experiment 20, a pasted CSV/results dump that followed the final print statement in a Python cell was removed from the public source because it was not executable Python. The experiment calculations were not redesigned.

The research originals, datasets, photographs, model weights and generated result files are not included. This is a code archive, not a complete independently reproducible dataset release. The notebooks were checked for valid notebook structure and ordinary Python syntax but were not re-executed against the original data.

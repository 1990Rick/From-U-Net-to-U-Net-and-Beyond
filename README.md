From U-Net to U-Net++ and Beyond
A Critical Retrospective on Nested and Dense Skip Pathway Innovations in Encoder–Decoder Architectures
Abstract

This repository provides a structured dataset accompanying a comprehensive retrospective analysis of encoder–decoder architectures for image segmentation, with particular emphasis on the evolution from U-Net to U-Net++ and subsequent hybrid models. The dataset consolidates architectural specifications, benchmarking results, computational efficiency metrics, and bibliometric trends across a wide range of studies published between 2015 and 2026. By organizing heterogeneous experimental results into a unified analytical framework, this resource enables systematic comparison, reproducibility analysis, and meta-evaluation of segmentation paradigms.

1. Introduction

The introduction of U-Net marked a paradigm shift in biomedical image segmentation by combining encoder–decoder symmetry with skip connections. Subsequent innovations—most notably U-Net++—introduced nested and dense skip pathways to address semantic gaps between encoder and decoder feature maps. In recent years, transformer-based architectures and hybrid models have further redefined segmentation performance and scalability.

Despite rapid advancements, comparative analysis across studies remains fragmented due to:

Heterogeneous datasets
Inconsistent evaluation metrics
Variability in experimental configurations

This repository addresses these challenges by compiling a harmonized dataset enabling cross-study comparison and longitudinal analysis.

2. Objectives

The primary objectives of this dataset are:

To provide a comprehensive comparative framework for U-Net variants and successors
To enable cross-dataset performance benchmarking
To analyze architectural evolution, particularly skip pathway innovations
To examine computational efficiency trade-offs
To support bibliometric and trend analysis in segmentation research
3. Dataset Description
3.1 Structure

The dataset is organized as a multi-sheet Excel workbook comprising 28 thematic sheets, each focusing on a distinct analytical dimension.

3.2 Components
3.2.1 Architectural Taxonomy
Canonical U-Net architecture
Nested skip pathways (U-Net++)
Dense and residual variants
Transformer-based hybrids (e.g., TransUNet, Swin-Unet, UNETR)
3.2.2 Performance Benchmarks
Dice Similarity Coefficient (DSC)
Intersection over Union (IoU)
Cross-dataset evaluation across:
Medical Segmentation Decathlon (MSD)
BraTS (2015–2024)
Cityscapes
ISIC, DRIVE, STARE, CHAOS, Kvasir-SEG
3.2.3 Computational Profiling
GPU benchmarking (e.g., NVIDIA V100)
Training time and inference latency
Parameter counts and FLOPs
3.2.4 Automated Configuration Analysis
nnU-Net self-configuring pipelines
Dataset-specific hyperparameter adaptation
Performance gains from automated optimization
3.2.5 Loss Function Evaluation
Dice loss vs. cross-entropy vs. hybrid losses
Sensitivity to class imbalance
Impact on convergence behavior
3.2.6 Bibliometric Analysis
Citation trajectories (2015–2026)
Model adoption trends
Evolution of research focus areas
4. Methodology

Data contained in this dataset were extracted directly from peer-reviewed publications, benchmark reports, and official dataset leaderboards. The compilation process involved:

Verbatim Extraction
Tables, figures, and reported metrics were transcribed without modification.
Normalization
Metrics were standardized where possible (e.g., Dice, IoU).
Categorization
Models and results were grouped into consistent analytical dimensions.
Cross-Referencing
Results were aligned across datasets to enable comparative evaluation.

No synthetic or interpolated data have been introduced.

5. Key Contributions

This repository contributes to the field by:

Providing a unified analytical dataset spanning over a decade of research
Enabling direct comparison of architectural innovations
Highlighting the impact of nested and dense skip connections
Bridging the gap between CNN-based and transformer-based segmentation models
Supporting meta-analysis and reproducibility studies
6. Applications

The dataset is suitable for:

Comparative evaluation of segmentation models
Benchmarking novel architectures
Meta-analytical research
Educational purposes in deep learning and medical imaging
Bibliometric and trend analysis
7. Limitations
Variability in experimental setups across studies may affect comparability
Not all datasets include identical evaluation protocols
Computational benchmarks are hardware-dependent
Some recent models may have limited publicly available data

Users are encouraged to consult original sources for methodological details.

8. Reproducibility and Usage

To use this dataset:

Download the Excel workbook from this repository
Navigate through thematic sheets
Perform:
Statistical analysis
Visualization
Model comparison
Research referencing

The dataset is intended as a secondary analytical resource, not a replacement for original experimental pipelines.

9. Citation

If this dataset contributes to your work, please cite:

From U-Net to U-Net++ and Beyond: A Critical Retrospective on Nested and Dense Skip Pathway Innovations in Encoder–Decoder Architectures

10. Future Work

Potential extensions include:

Integration of real-time benchmarking pipelines
Inclusion of additional transformer-based architectures
Expansion to non-medical segmentation datasets
Automated update pipelines for new publications
11. Acknowledgments

This dataset builds upon the collective contributions of the research community in medical image segmentation, deep learning, and computer vision.

12. License

Apache-2.0

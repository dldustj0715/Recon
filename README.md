# Disagreement-Conditioned Time–Filterbank Reconciliation for Wearable Human Activity Recognition

![Overall architecture](overall.png)

This repository implements the methodology and experimental comparisons presented in the paper "Disagreement-Conditioned Time–Filterbank Reconciliation for Wearable Human Activity Recognition."

## Paper Overview

**Abstract**: Time-domain and filterbank representations of wearable inertial signals provide complementary information for human activity recognition (HAR), but their consistency varies across samples. This work proposes a disagreement-conditioned reconciliation framework that learns how to combine these representations according to each sample's characteristics. A Perceiver-style encoder models temporal dependencies, while a learnable multiscale filterbank extracts complementary motion features. A jointly trained estimator derives a sample-specific reconciliation strength from feature- and prediction-level discrepancy cues, including feature similarity, relative feature distance, predictive entropy, and top-1 prediction agreement. The learned adjustment coordinates selective feature fusion, interpolation toward a branch-symmetric reference, and cross-branch agreement learning. The framework is evaluated on five public HAR datasets using subject-independent protocols. It achieves the highest Macro-F1 among the controlled fusion alternatives, with scores ranging from 0.9653 to 0.9845. Replacing the learned sample-wise reconciliation strengths with constant or shuffled values reduces Macro-F1 on UCI-HAR and PAMAP2, supporting the contribution of sample-specific adaptation. Component ablations, discrepancy-cue analyses, controlled sensing perturbations, and Raspberry Pi measurements further characterize the mechanism's contribution, robustness, and computational trade-offs.

## Dataset

This repository does not include the datasets. Please download them from their official sources and configure the corresponding dataset paths before running the experiments.

* **UCI-HAR** dataset is available at https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones
* **MotionSense** dataset is available at https://www.kaggle.com/datasets/malekzadeh/motionsense-dataset
* **MHEALTH** dataset is available at https://archive.ics.uci.edu/dataset/319/mhealth+dataset
* **WISDM** dataset is available at https://www.cis.fordham.edu/wisdm/dataset.php
* **PAMAP2** dataset is available at https://archive.ics.uci.edu/dataset/231/pamap2+physical+activity+monitoring

## Codebase Overview

* `model.py`: Implementation of the proposed disagreement-conditioned time–filterbank reconciliation framework, including a Perceiver-style time-domain encoder, a learnable multi-scale filterbank encoder, auxiliary branch classifiers, a disagreement-descriptor and coefficient estimator, a disagreement-conditioned reconciliation module, and the complete training objective.
* `comparison_models/`: Implementations of the representative HAR baselines used for the controlled comparison in the paper.
  * `DeepConvLSTM.py`: DeepConvLSTM baseline with stacked 1D convolutional layers followed by a two-layer LSTM.
  * `CNN-attention.py`: CNN–attention baseline with 1D convolutional blocks followed by multi-head self-attention and temporal average pooling.
  * `TransformerEncoder.py`: Transformer encoder baseline with learnable positional embeddings and a pre-norm Transformer encoder.
  * `Mamba.py`: Mamba-like selective state-space model (SSM) baseline with stacked selective SSM blocks.

## Citing this Repository

If you use this code in your research, please cite:

```bibtex
@misc{Lee2026Disagreement,
  title  = {Disagreement-Conditioned Time--Filterbank Reconciliation for Wearable Human Activity Recognition},
  author = {Yeonseo Lee and Myung-Kyu Yi},
  year   = {2026},
  note   = {Manuscript under review}
}
```

## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.

## Contact

For questions or issues, please contact:

* Yeonseo Lee : dl-dustj0715@gachon.ac.kr

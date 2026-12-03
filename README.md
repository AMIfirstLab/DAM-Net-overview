# DAM-Net

> [!NOTE]
> **Code availability.** The [implementation repository](https://github.com/AMIfirstLab/DAM-Net) is private. This page preserves the original project documentation and figures. References to a public demo describe the previously published implementation. Running the examples or opening linked source files requires access to the implementation repository.

This repository is the official implementation of DAM-Net: Densely Attention Mechanism-Based Network for COVID-19 Detection in chest X-rays.

## Requirements
* Pytorch 1.10.2
* Numpy 1.21.5
* SkLearn 1.0.2

## Introduction
**DAM-Net** adaptively extracts spatial features of COVID-19 from the infected regions with various appearances and scales. It is composed of dense layers, channel attention layers, adaptive downsampling layer and label smoothing regularization loss function. Dense layers extract the patial features and the channel attention approach adaptively builds up the weights of major feature channels and suppresses the redundant feature representations. DAM-Net was trained using cross-entropy loss function along with label smoothing to limit hte effect of interclass similarity.

<p align="center">
  <img width="460" height="500" src="images/model.PNG">
</p>

## Results on COVIDX dataset
The results achieved on covid-x dataset are shown below, we have also compared our results with other other existing techniques.

<p align="center">
  <img width="600" height="300" src=images/comp_table.PNG>
</p>

## Ablation results
To show how each part of our model effects the results we have performed ablation study by performing experiments by removing specific parts of our model, these results are shown below.

<p align="center">
  <img width="500" height="100" src=images/ablation.PNG>
</p>

<details>
<summary>Project file structure</summary>

```text
DAM-Net/
├── README.md [public]
├── images/
│   ├── ablation.PNG [public]
│   ├── comp_table.PNG [public]
│   └── model.PNG [public]
├── data_loaders.py [private]
├── info.txt [private]
├── model.py [private]
├── requirements.txt [private]
├── training_script.py [private]
└── utils.py [private]
```

</details>

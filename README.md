# TSC-Net
TSC-Net is a deep learning network designed for tree species classification from sparse canopy point clouds.
This repository contains the official implementation of:

**"Urban Tree Species Classification from LiDAR Point Clouds with RGB Spectral Attributes via Deep Learning"**

TSC-Net is a deep learning framework designed for tree species classification under sparse canopy point cloud conditions in urban environments.

Unlike existing tree classification methods that usually rely on complete individual-tree point clouds, TSC-Net focuses on realistic urban scenarios where canopy structures are incomplete after vegetation extraction and filtering.

The proposed framework integrates vertical structural information and multi-scale canopy morphology to improve species discrimination from sparse point clouds.

---

## Overview

Urban LiDAR point clouds often suffer from severe sparsity after ground removal, building filtering, and canopy extraction. This leads to incomplete representation of tree morphology and spectral characteristics.

To address this challenge, we propose TSC-Net consisting of:

- **Sparse convolution backbone**
- **Vertical Hierarchy Module (VHM)**
- **Multiscale Canopy Module (MCM)**
- **Adaptive feature weighting fusion module**

The network performs point-wise tree species prediction, which can be further aggregated into canopy-cluster-level species labels through majority voting.

## Key Components

### 1. Vertical Hierarchy Module (VHM)

VHM explicitly models vertical structural characteristics of tree canopies.

It introduces height encoding and vertical-aware sparse convolution operations to capture:

- vertical canopy layering;
- height-dependent morphology;
- structural differences among tree species.


### 2. Multiscale Canopy Module (MCM)

MCM extracts canopy morphology using multiple receptive fields.

Three branches with different kernel sizes are adopted:

- 3 × 3 × 3 convolution:
  local canopy details

- 5 × 5 × 5 convolution:
  intermediate-scale structures

- 7 × 7 × 7 convolution:
  global canopy morphology


### 3. Adaptive Feature Fusion

A lightweight weighting network dynamically learns the contribution of VHM and MCM features.

This enables the network to automatically balance:

- vertical structural characteristics;
- multi-scale canopy morphology.

Install dependencies:

```bash
conda create -n tscnet python=3.7
conda activate tscnet

pip install -r requirements.txt


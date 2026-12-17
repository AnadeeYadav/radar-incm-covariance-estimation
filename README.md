# Development of an Interference-Plus-Noise Covariance Matrix Estimation Method for SOJ Environments with Limited Snapshots and Rapidly Varying Jamming Conditions

## Overview

Radar systems operating in the presence of intentional interference, particularly **Stand-Off Jamming (SOJ)**, require accurate estimation of the Interference-Plus-Noise Covariance Matrix (INCM) for effective interference suppression and adaptive beamforming.

Conventional Sample Covariance Matrix (SCM) estimation can become unreliable when only a limited number of snapshots are available. Additionally, rapidly changing jammer directions and power levels make it difficult for conventional estimation methods to track the interference environment accurately.

This project investigates and implements covariance matrix estimation techniques to address these challenges using Python-based radar signal simulation.

A proposed hybrid estimation approach combining exponential weighting, shrinkage estimation, and diagonal loading is evaluated against conventional covariance estimation methods.

## Objectives

- Model a Uniform Linear Antenna Array (ULA) for radar signal reception.
- Simulate target signals, jammer signals, and complex Gaussian noise.
- Implement conventional Sample Covariance Matrix estimation.
- Analyze covariance estimation accuracy under limited snapshots.
- Investigate shrinkage estimation and diagonal loading for improved matrix conditioning.
- Implement adaptive covariance estimation using exponential weighting.
- Develop a hybrid covariance estimation approach.
- Evaluate estimation performance under rapidly varying jamming conditions.
- Compare the proposed approach against conventional estimation techniques.

## Methodology

The project follows an eight-stage implementation and evaluation process.

| Notebook | Description |
|---|---|
| 01 | Radar Signal Modeling |
| 02 | Conventional SCM Baseline |
| 03 | Limited Snapshot Analysis |
| 04 | Shrinkage and Regularization |
| 05 | Adaptive Covariance Estimation |
| 06 | Proposed Hybrid Method |
| 07 | Rapidly Varying Jamming Scenarios |
| 08 | Final Performance Evaluation |

### Proposed Hybrid Approach

The proposed method combines three techniques:

1. **Exponential Weighting:** Gives greater importance to recent observations to track changing interference conditions.
2. **Shrinkage Estimation:** Combines the estimated covariance matrix with a scaled identity matrix to improve conditioning.
3. **Diagonal Loading:** Adds a diagonal regularization term to improve numerical stability.

The exponentially weighted covariance is:

\[
R_{EW}(t)=\beta R_{EW}(t-1)+(1-\beta)R_{\text{block}}(t)
\]

The shrinkage estimator is:

\[
R_{SH}=(1-\alpha)R_{EW}+\alpha\mu I
\]

where:

\[
\mu=\frac{\operatorname{tr}(R_{EW})}{N}
\]

The final hybrid estimate is:

\[
R_{\text{Hybrid}}=R_{SH}+\delta I
\]

Here, \(\beta\) is the forgetting factor, \(\alpha\) is the shrinkage factor, and \(\delta\) is the diagonal loading parameter.

## Simulation Configuration

The radar environment is simulated using a Uniform Linear Array (ULA).

| Parameter | Value |
|---|---:|
| Number of antenna elements | 8 |
| Wavelength | 1.0 |
| Antenna spacing | 0.5 wavelengths |
| Target direction | 10° |
| Initial jammer direction | 40° |
| Initial jammer power | 10 |
| Noise power | 1 |
| Maximum snapshots | 500 |
| Snapshot scenarios | 5, 10, 20, 50, 100, 500 |

Complex Gaussian noise and jammer signals are generated to construct synthetic radar observations.

The interference-plus-noise covariance matrix is theoretically modeled as:

\[
R_{\text{IN}}=P_j aa^H+\sigma^2 I
\]

where \(P_j\) represents jammer power, \(a\) is the jammer steering vector, and \(\sigma^2\) is the noise power.

The desired target signal is excluded from the INCM estimation data.

## Covariance Estimation Methods

The following methods are investigated:

- Sample Covariance Matrix (SCM)
- Diagonal Loading
- Shrinkage Estimation
- Exponentially Weighted Covariance (EWC)
- Proposed Hybrid Covariance Estimation

## Performance Evaluation

The estimation methods are evaluated using the following metrics.

### 1. Relative Frobenius Error

Measures the difference between the estimated covariance matrix and the theoretical covariance matrix.

\[
E=\frac{\|R_{\text{estimated}}-R_{\text{true}}\|_F}
{\|R_{\text{true}}\|_F}
\]

A lower value indicates better covariance estimation accuracy.

### 2. Condition Number

Evaluates the numerical conditioning and stability of the covariance matrix.

### 3. Minimum Eigenvalue

Used to examine covariance matrix positive semi-definiteness and numerical stability.

### 4. Matrix Rank

Evaluates the effect of limited snapshots on covariance matrix rank.

### 5. Dynamic Tracking Performance

Evaluates how effectively the estimation methods respond to sudden changes in jammer direction and power.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
Radar-INCM-Covariance-Estimation/
│
├── notebooks/
│   ├── 01_radar_signal_modeling.ipynb
│   ├── 02_scm_baseline.ipynb
│   ├── 03_limited_snapshot_analysis.ipynb
│   ├── 04_shrinkage_and_regularization.ipynb
│   ├── 05_adaptive_covariance_estimation.ipynb
│   ├── 06_proposed_hybrid_method.ipynb
│   ├── 07_rapidly_varying_jamming.ipynb
│   └── 08_performance_evaluation.ipynb
│
├── results/
│   ├── figures/
│   └── tables/
│
├── requirements.txt
└── README.md
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the project directory

```bash
cd YOUR_REPOSITORY
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the notebooks

Execute the notebooks sequentially from `01_radar_signal_modeling.ipynb` to `08_performance_evaluation.ipynb`.

Each notebook contains its own simulation setup and can regenerate its required synthetic data.

## Results

The project generates comparative plots and CSV performance tables covering:

- Theoretical versus estimated covariance matrices.
- Covariance eigenvalue distributions.
- Estimation error under different snapshot counts.
- Effects of shrinkage and diagonal loading.
- Adaptive covariance tracking.
- Performance under rapidly varying jammer conditions.
- Final comparison of covariance estimation methods.

Generated figures are stored in `results/figures/`, and numerical results are stored in `results/tables/`.

## Limitations

- The evaluation uses synthetically generated radar signals rather than real-world radar measurements.
- The primary simulation considers a single jammer.
- The jammer and noise models use simplified statistical assumptions.
- Performance depends on the selected forgetting, shrinkage, and loading parameters.
- Further validation is required before applying the approach to operational radar systems.

## Future Scope

- Extend the simulation to multiple simultaneous jammers.
- Investigate non-Gaussian and correlated interference.
- Explore advanced adaptive covariance estimation algorithms.
- Integrate adaptive beamforming techniques.
- Evaluate performance using real radar datasets or hardware-based measurements.

## Conclusion

This project investigates the limitations of conventional interference-plus-noise covariance matrix estimation in radar environments characterized by limited snapshots and rapidly varying jamming conditions.

Through simulation and comparative evaluation, different covariance estimation and regularization techniques are investigated. A hybrid approach combining exponential weighting, shrinkage estimation, and diagonal loading is developed to address the challenges of temporal adaptation and covariance matrix conditioning.

The project provides a simulation-based framework for studying adaptive INCM estimation and its potential application in radar interference suppression.

---

**Project Type:** Academic Research / Radar Signal Processing / Python Simulation

**Domain:** Radar Systems, Adaptive Signal Processing, Electronic Warfare, Covariance Matrix Estimation

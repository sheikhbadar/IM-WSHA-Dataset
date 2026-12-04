# IM-WSHA: Intelligent Media–Wearable Smart Home Activities Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15255380.svg)](https://doi.org/10.5281/zenodo.15255380)
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://doi.org/10.34740/KAGGLE/DSV/9755156)

The **Intelligent Media–Wearable Smart Home Activities (IM-WSHA)** dataset is a wearable sensor-based human activity recognition dataset containing inertial measurements collected during everyday activities in a smart home environment.

The dataset was developed to support research in **human activity recognition (HAR), wearable sensing, machine learning, and smart home applications**. It includes both static and dynamic activities, several of which exhibit similar movement patterns, making their classification challenging.

## Dataset Overview

| Attribute | Description |
|---|---|
| Dataset | IM-WSHA |
| Participants | 10 |
| Activities | 11 |
| Wearable sensors | 3 IMU devices |
| Sensor locations | Wrist, chest, and thigh |
| Sensor measurements | Accelerometer, gyroscope, and magnetometer |
| Measurement axes | X, Y, Z |
| Sensor features | 27 (9 per sensor) |
| Activity label | 1 column |
| Effective sampling rate | Approximately 20 Hz in the released data |
| Recording duration | Approximately 45–60 seconds for timed activities |
| Data format | Text files (.txt) |

The participants were between **19 and 60 years old**, with body weights ranging from **55 to 85 kg**.

## Activity Classes

The dataset contains 11 activities representing common household tasks, sedentary behaviour, and physical movement.

| ID | Activity | Recording protocol |
|---|---|---|
| 1 | Using Computer | 1 minute |
| 2 | Phone Conversation | 1 minute |
| 3 | Vacuum Cleaning | 1 minute |
| 4 | Reading Book | 1 minute |
| 5 | Watching TV | 1 minute |
| 6 | Ironing | 1 minute |
| 7 | Walking | 1 minute |
| 8 | Exercise | 1 minute |
| 9 | Cooking | 1 minute |
| 10 | Drinking | 20 repetitions |
| 11 | Brushing Hair | 20 repetitions |

The dataset includes activities involving different degrees of movement, from relatively stationary behaviours, such as reading and watching television, to more dynamic actions, such as walking, exercising, and vacuum cleaning.

## Sensor Configuration

Three body-worn inertial measurement units (IMUs) were used to capture human motion at different body locations:

- **Wrist:** Upper-limb and hand movements
- **Chest:** Torso movement and posture
- **Thigh:** Lower-limb movement and locomotion

Each IMU records three types of measurements along the X, Y, and Z axes:

| Measurement | Description | Columns |
|---|---|---|
| Accelerometer | Linear acceleration | `ax`, `ay`, `az` |
| Gyroscope | Angular velocity | `gx`, `gy`, `gz` |
| Magnetometer | Magnetic field measurements | `mx`, `my`, `mz` |

### Data Structure

Each observation contains 28 columns: one activity label and 27 sensor measurements.

```text
activity_label
ax1 ay1 az1 gx1 gy1 gz1 mx1 my1 mz1
ax2 ay2 az2 gx2 gy2 gz2 mx2 my2 mz2
ax3 ay3 az3 gx3 gy3 gz3 mx3 my3 mz3
```

The numerical suffixes `1`, `2`, and `3` identify the three IMU data streams.

**Note:** The correspondence between numbered sensor streams and body locations should be verified against the original acquisition configuration before being treated as definitive.

## Data Collection and Preprocessing

Participants performed the 11 activities while wearing three IMU sensors positioned on the wrist, chest, and thigh.

The original recordings were collected over longer durations at a higher sampling frequency. During preprocessing, the recordings were shortened to approximately one minute for the timed activities and downsampled.

The released dataset therefore has an **estimated effective sampling rate of approximately 20 Hz**, based on the number of retained observations and nominal recording durations.

The activity recordings vary in duration, while drinking and brushing hair were performed as repetition-based activities rather than fixed-duration tasks.

The dataset description reports 220 inertial data sequences, including recordings used for training and testing activity recognition models.

## Research Applications

IM-WSHA can be used to investigate:

- Human activity recognition using wearable sensors
- Classification of static and dynamic daily activities
- Multisensor fusion and feature extraction
- Machine learning and deep learning for time-series classification
- Recognition of activities with similar motion patterns
- Smart home monitoring and context-aware applications

The dataset provides an opportunity to study how motion information from different body locations contributes to recognising everyday activities.

## Dataset Access

The dataset is publicly available through the following repositories:

**Zenodo:** https://doi.org/10.5281/zenodo.15255380

**Kaggle:** https://doi.org/10.34740/KAGGLE/DSV/9755156

## Dataset Visualization

![IM-WSHA Dataset Visualization](https://user-images.githubusercontent.com/49350595/93660581-f197f800-fa69-11ea-8439-51d574360e98.png)

*Visualization of inertial sensor measurements from the IM-WSHA dataset.*

## Publications and Citation

If you use the IM-WSHA dataset in your research, please cite the following publications.

**1. Entropy (2020)**

S. Badar ud din Tahir, A. Jalal, and K. Kim, "Wearable Inertial Sensors for Daily Activity Analysis Based on Adam Optimization and the Maximum Entropy Markov Model," *Entropy*, vol. 22, no. 5, p. 579, May 2020.

**2. ICACS (2020)**

S. Badar ud din Tahir, A. Jalal, and M. Batool, "Wearable Sensors for Activity Analysis using SMO-based Random Forest over Smart Home and Sports Datasets," *2020 3rd International Conference on Advancements in Computational Sciences (ICACS)*, Lahore, Pakistan, 2020, pp. 1–6.

## Contact

For questions about the dataset, research collaborations, or additional information, please contact:

**S. Badar ud din Tahir**

Email: badar@protonmail.com

---

If you find this dataset useful in your research, please consider citing the associated publications and acknowledging the IM-WSHA dataset.

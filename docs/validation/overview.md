# Validation Overview

The validation stage evaluates the complete measurement pipeline using recorded sensor data collected under different motion conditions.

7 custom datasets were recorded, covering rest, controlled arm movements, walking, jogging and irregular whole-body motion. All custom recordings were collected from a single participant.

The validation focuses on two main outputs:

- heart-rate estimation,
- SpO₂ estimation.

In addition to the custom recordings, selected data from the first four participants of the **HealthRing RingDatasetV2.1** dataset were used for additional validation. These recordings were collected at rest during controlled reduction of blood oxygen saturation and provided reference HR and SpO₂ values over a wider saturation range.

## Heart-Rate Validation

Heart-rate results from the custom recordings are compared with measurements recorded using an ECG chest strap.

Both the raw HR output produced by the state machine and the final smoothed HR are evaluated.

The analysis includes:

- result availability,
- MAE and RMSE,
- bias and maximum error,
- percentage of estimates within ±5 BPM,
- percentage of estimates within ±10% or 5 BPM,
- HR tracking over time,
- aggregate agreement with the ECG reference.

The detailed results are available in [heart_rate.md](heart_rate.md).

## SpO₂ Validation

The custom recordings are used to evaluate SpO₂ result availability, stability and behavior under different motion conditions.

No independent reference pulse oximeter was recorded during the custom measurements, and valid SpO₂ estimates remained within approximately **99–100%**.

The external dataset is used to evaluate SpO₂ estimation against reference values across a wider saturation range.

The detailed results are available in [spo2.md](spo2.md).

## Validation Data

Descriptions of the custom datasets, activity conditions and recording durations are available in [datasets.md](datasets.md).

The custom recordings include:

- rest,
- linear arm movements,
- rotational arm movements,
- marching in place,
- brisk walking,
- jogging,
- random motion.

Together, these recordings provide progressively more difficult conditions for evaluating the influence of motion on PPG-based measurements.
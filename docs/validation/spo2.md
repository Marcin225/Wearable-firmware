# SpO2 Validation

SpO2 estimation was evaluated using the same seven custom recordings used for heart-rate validation.

No independent reference SpO2 measurement was recorded during the custom tests. These recordings were therefore used mainly to evaluate result availability, stability and behavior under different motion conditions.

The firmware reports SpO2 only when a valid heart-rate result is available and the HR state machine is in the `STABLE` state. During `ALERT`, `UNCERTAIN` or `RECOVERY`, the SpO2 result is suppressed.

Across all valid measurement windows in the custom recordings, the estimated SpO2 remained within approximately **99-100%**.

## SpO2 Availability

| Dataset | Valid SpO2 ratio [%] |
| :--- | ---: |
| Rest | 35.09 |
| Linear arm motion | 46.58 |
| Rotational motion | 10.00 |
| Marching in place | 6.88 |
| Brisk walk | 22.36 |
| Jogging | 41.61 |
| Random motion | 45.34 |

The valid SpO2 ratio is relatively low due to the strict reporting conditions. A result is reported only when a reliable heart-rate estimate is available and the state machine remains in the `STABLE` state.

## Example Results

### Rest

![SpO2 validation - rest](figures/spo2_rest_chart.png)

During rest, the SpO2 estimate remains stable at approximately 99% for all valid measurement windows.

### Brisk Walk

![SpO2 validation - brisk walk](figures/spo2_brisk_walk_chart.png)

Brisk walking produces considerably more periods where the signal is considered unreliable. SpO2 is therefore suppressed during these intervals.

When the signal is accepted, the estimated SpO2 remains within approximately 99–100%.

## External Dataset Validation

SpO2 accuracy was additionally evaluated using the external HealthRing dataset, which provides reference saturation values across a wider measurement range.

| Metric | Result |
| :--- | ---: |
| Valid ratio | 91.58% |
| MAE | 3.49 p.p. |
| RMSE | 4.01 p.p. |
| Bias | +3.38 p.p. |

The positive bias indicates a tendency to overestimate SpO2, with larger differences appearing at lower reference saturation values.

One likely factor is the lookup table used by the algorithm. The current implementation uses the SpO2 characteristic provided for the Maxim MAX30102, while the HealthRing recordings were collected using a different optical system. Differences in the optical path, LED characteristics, photodiode response and sensor configuration can change the relationship between the RED and IR signals used for SpO2 estimation.

The lookup table also assigns high SpO2 values to a relatively wide range of RED/IR ratio values, particularly near the upper end of the saturation range. This may contribute to the observed tendency to overestimate SpO2 when processing data from a different optical system.

## Limitations

The custom recordings provide useful information about SpO2 stability and availability under motion, while the external dataset allows the algorithm to be evaluated across a wider saturation range.

Further improvement would require calibration using reference measurements collected with the final hardware. These measurements could be used to derive a custom RED/IR characteristic and create a dedicated lookup table better matched to the MAX30102 implementation used in the prototype.
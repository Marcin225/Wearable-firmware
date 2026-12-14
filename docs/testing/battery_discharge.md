# Battery Runtime Test

The battery runtime was measured using the 3.7 V 400 mAh Li-Po battery during continuous normal operation.

During the entire test:

- sensor acquisition remained active,
- heart-rate and SpO₂ processing was running,
- Bluetooth Low Energy communication with the mobile application remained active,
- deep sleep was not entered.

The test started after fully charging the battery and ended when the device powered off automatically.

## Result

**Measured runtime: 15 h 55 min**

The recorded battery state-of-charge curve is shown below.

<p align="center">
  <img src="../images/battery_discharge.png" width="750" alt="Battery discharge characteristic">
</p>

The reported state of charge did not correspond perfectly to the actual remaining runtime. The fastest decrease occurred between approximately 50% and 10%, which lasted about 2 h 39 min.

After the MAX17048 reported 0%, the device continued operating for approximately 1 h 55 min. The maximum reported level after charging was also 97% instead of 100%.

This indicates that the MAX17048 state-of-charge estimation was not fully matched to the battery used in the prototype. Further adjustment of the battery-level estimation could improve the accuracy of the reported percentage.

Despite this, the test confirmed almost 16 hours of continuous operation with active measurements and BLE communication.
# Live CNN Target Detection for Monostatic ISAC

A CNN detector working on range-Doppler maps from a **USRP B210** in a monostatic sensing setup. Both recordings below are **live over-the-air demonstrations, not simulations**.

The detector circles each target on the map and reports its range (R), radial velocity (v) and confidence score.

## Demonstrations

<table>
<tr>
<th width="50%">RX gain 40 dB, noise floor −80 dB</th>
<th width="50%">RX gain 70 dB, noise floor −50 dB</th>
</tr>
<tr>
<td>


https://github.com/user-attachments/assets/0b2740eb-d056-4790-8f73-e793abaf7227


</td>
<td>


https://github.com/user-attachments/assets/bbb0a7a6-2dd2-42d2-aed6-f261614f2508


</td>
</tr>
</table>

### RX gain 40 dB

- With no target in view, the detector reports no detections.
- A target then appears and is tracked at about 7.2 m, 5.1 m, 4.5 m, 3.6 m and 2.1 m as it closes in.
- Confidence scores in the sampled detections range from 0.54 to 0.77.

### RX gain 70 dB

- The background of the map is much stronger, in line with the higher noise floor.
- A target is detected approaching from about 6.6 m to 3.0 m, then moving away from about 2.1 m to 4.2 m.
- One sampled frame also shows a second, low-confidence detection at about 66 m (score 0.51), which is likely a false alarm.

## Setup

| Parameter | 40 dB run | 70 dB run |
|---|---|---|
| Hardware | USRP B210 | USRP B210 |
| Sensing mode | Monostatic | Monostatic |
| RX gain | 40 dB | 70 dB |
| Noise floor | −80 dB | −50 dB |
| Detection threshold | 0.5 | 0.5 |
| Doppler notch | 0 bins | 4 bins |
| Inference | CPU, about 0.4 s per frame | CPU, about 0.4 s per frame |

## Reading the display

- **Axes:** Doppler bin (horizontal) and range bin (vertical). Color shows power in dB.
- **Velocity sign:** a negative value means the target is approaching, a positive value means it is moving away.
- **White circle:** a CNN detection above the threshold.

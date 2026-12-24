# Bench observations and a yaw clipping test

A robot heading of **358.64°** appeared on the sensor ESP32's serial monitor. Sending that heading through the current LoRa encoder would yield **32.767°** at the receiver. A valid packet can therefore carry the wrong heading even when every byte reaches the receiver intact.

## Observations from the original bench run

| Observation point | Recorded values | What this checks |
| --- | --- | --- |
| Sensor ESP32 serial output | Temperature readings of 23.19 °C and incoming `angular.z` values of 358.64° | The same controller read the probe and handled robot telemetry. |
| ROS 2 echo of `/esp32/temperature` | 22.9375, 23.0 and 22.9375 °C | The computer received temperature messages from the microcontroller. The 0.0625 °C step matches the probe's 12-bit resolution. |

The two captures lack a common timestamp. Their readings cannot be paired to estimate sensor error or network latency.

## Compare both ends of the radio link

In the recorded LoRa demonstration, the transmitter and receiver monitors show the same six decoded fields for sequence numbers 116 through 124. The three linear fields are zero throughout this excerpt. Three examples show how the angular fields change between frames.

| Sequence | Transmitter `PACKED` angular fields | Receiver `IMU OK` angular fields |
| --- | --- | --- |
| 116 | `-0.023 -0.022 0.473` | `-0.023 -0.022 0.473` |
| 121 | `-0.022 -0.022 0.465` | `-0.022 -0.022 0.465` |
| 124 | `-0.025 -0.022 0.458` | `-0.025 -0.022 0.458` |

This comparison checks the values **after** quantization. Nine consecutive matching frames provide a spot check of decoding. Measuring packet loss or latency would require a longer, timestamped capture.

## Trace the heading through the firmware

The [transmitter](../firmware/sx1278_imu_transmitter/sx1278_imu_transmitter.ino) multiplies `angular.z` by 1,000. For the observed heading, the result is approximately 358,640. The conversion function clamps it to 32,767 before writing the signed 16-bit field. The [receiver](../firmware/heltec_imu_receiver/heltec_imu_receiver.ino) divides that value by 1,000.

The transmitter computes the checksum after clamping. A matching checksum is consistent with the clipped value. The calculation above predicts the decoded result from the firmware. The original captures did not pair this sample with a specific received frame.

## Reproduce the boundary on a test bench

Follow the [setup guide](setup.md) with the transmitter and receiver on an isolated bench. Stop the normal robot publisher so that only the test publisher supplies `/robot/imu`. Use a fresh ROS 2 terminal configured for the same domain as the agent.

```bash
ros2 topic pub --once /robot/imu geometry_msgs/msg/Twist '{angular: {z: 12.5}}'
ros2 topic pub --once /robot/imu geometry_msgs/msg/Twist '{angular: {z: 358.64}}'
```

Run one command at a time. Wait for a matching sequence number in the transmitter's `PACKED` and receiver's `IMU OK` lines before changing the input.

| Published yaw | Expected last angular field at both endpoints |
| --- | --- |
| 12.5° | `12.500` |
| 358.64° | `32.767` |

The sender can repeat its most recent sample. A new sequence number counts a transmission attempt. To check that a new ROS sample arrived, look for the change in the angular field.

For full-circle yaw, one option is to encode hundredths of a degree after wrapping the angle into the interval [−180°, 180°). This would map 358.64° to −1.36° and store −136. Such a change requires a new [packet type](packet-format.md) so both endpoints agree on the scale.

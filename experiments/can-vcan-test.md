# CAN / vCAN Testing Notes

## Setup

```bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
```

## Test 1: Basic Frame Send/Receive

```bash
# Terminal 1: listen
candump vcan0

# Terminal 2: send
cansend vcan0 100#deadbeef

# Result: received correctly
vcan0  100   [4]  DE AD BE EF
```

## Test 2: DBC Decode

Using `vehicle-interface-embedded-can/dbc/sample_vehicle.dbc`:

Signal `TargetSpeed` on frame 0x064:
- Start bit: 0, Length: 16, Factor: 0.01, Offset: 0

Send raw `64#E803` → raw = 0x03E8 = 1000 → 1000 × 0.01 = **10.0 m/s** ✓

## Test 3: ROS2 ↔ CAN Round-Trip

1. Publish: `ros2 topic pub /vehicle/command ... target_speed: 5.0`
2. Observe `candump vcan0`:
   - Frame 0x064 appears at ~50 Hz
   - Byte 0-1: 0xF401 (= 500 → 500 × 0.01 = 5.0 m/s) ✓
3. Inject status: `cansend vcan0 C8#F4014C050000`
4. `ros2 topic echo /vehicle/status`:
   - `actual_speed: 5.0` ✓

## Failure: CAN Bus Error Under Load

Sent 200 Hz on vcan0 (no physical limit) → no errors.
On physical CAN at 500 kbps with 8 nodes → saw "Error Frame" at 180 Hz total bus load.
Fix: reduce VehicleStatus to 50 Hz, IMU to 100 Hz.

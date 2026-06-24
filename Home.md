# 📘 FootSense - Smart Shoe Insole Project Documentation

Many people develop uneven or inefficient walking patterns over time without realizing it — small issues in pressure distribution, balance, or gait that go unnoticed until they cause discomfort, injury, or reduced physical performance. There's currently no easy, everyday way for someone to actually see how they walk and catch these problems early.

---
# Proposed Solution

FootSense is a smart insole system that continuously monitors how weight is distributed across the foot and how each step is taken. Pressure sensors (FSRs) embedded in a gel insole, paired with a motion sensor (IMU) in a compact external module, capture real-time gait and balance data. This data is sent wirelessly to a mobile device, where it's analyzed and turned into clear, actionable insights — like incorrect steps per 1000, pressure imbalance, and impact patterns — helping users improve posture, prevent injury, and refine their movement over time.

---

## Additional Details

System components: Gel insole with embedded FSR pressure sensors, an external module (ESP32 + MPU6050 IMU) for processing and motion sensing, and a mobile app for visualization and analysis.
3D printed parts: Custom enclosure for the electronics, an insole sensor support layer, a wire routing channel, and a protective sensor layer — all designed for durability and comfort.
Optional feedback: Vibration motor for real-time alerts when an unsafe gait pattern is detected.
Use cases: Injury prevention and recovery, posture correction, and athletic training/performance insights.


---

### TL;DR

Smart insole that tracks pressure & gait, then turns it into clear feedback to fix posture, prevent injury & improve movement.

---


# CyberDog Learning

A collection of Python scripts and ROS2 nodes for controlling and prototyping autonomous behaviors on the CyberDog robot platform. The project covers basic locomotion, posture management, sensor data processing, computer vision tracking, and network communication.

## 📦 Prerequisites & Installation

### System Requirements
- **ROS2 Distribution**: Humble or Iron (or compatible)
- **Python**: 3.8+
- **Custom Messages**: This project relies on a custom ROS2 package named `protocol` containing `MotionServoCmd.msg` and `MotionResultCmd.srv`. Ensure it is built in your workspace.

### Python Dependencies
```bash
pip install rclpy opencv-python numpy cv_bridge
```

### Workspace Setup
1. Clone the `protocol` message definitions into your ROS2 workspace `src/` directory.
2. Source your ROS2 environment:
   ```bash
   source /opt/ros/<distro>/setup.bash
   ```
3. Build the workspace:
   ```bash
   colcon build --packages-select protocol
   source install/setup.bash
   ```

## 📂 Project Structure

| Module | Files | Description |
|--------|-------|-------------|
| **Basic Locomotion** | `forward.py`, `backward.py`, `rotate.py`, `step.py` | Publishes `MotionServoCmd` to control linear/angular velocity and step height. |
| **Posture Control** | `sit.py`, `stand.py` | Calls the `/cyberdog/motion_result_cmd` service to trigger predefined postures. |
| **Sensors** | `ultrasonic.py` | Subscribes to ultrasonic payload `Range` messages and logs distance data. |
| **Computer Vision** | `track.py` | OpenCV-based color tracking with interactive trackbars for HSV range tuning. |
| **Advanced Navigation** | `二号机的核心代码（复赛阶段）.py` | Fusion of camera (`Image`) and ultrasonic data for autonomous target tracking and obstacle avoidance. |
| **Networking** | `client.py`, `server.py` | Basic TCP socket communication examples. |

## 🚀 Usage

Run the scripts directly using Python or via `ros2 run`. Ensure you are in a terminal with the ROS2 environment sourced.

### 1. Basic Motion Control
```bash
# Move forward (default speed_x = 0.3)
python3 forward.py

# Move backward
python3 backward.py

# Rotate in place
python3 rotate.py

# Stand idle / step in place
python3 step.py
```

### 2. Posture Commands
```bash
# Trigger sitting posture
python3 sit.py

# Trigger standing posture
python3 stand.py
```

### 3. Sensor & Vision
```bash
# Subscribe to ultrasonic sensor data
python3 ultrasonic.py

# Open color tracking interface (adjust trackbars in the GUI)
python3 track.py

# Run advanced camera+sensor fusion tracking node
python3 二号机的核心代码（复赛阶段）.py
```

### 4. Network Communication
```bash
# Start server (default port: 40008)
python3 server.py

# Connect to server and receive message
python3 client.py
```

## 📝 Notes & Known Issues
- **Hardcoded Paths**: `walk.py` contains a hardcoded `sys.path.append("/home/mi/workplace/src/learning/learning")`. Adjust this path to match your actual workspace directory.
- **Camera Requirements**: The advanced tracking node expects a mono8 image stream from `/camera/infra1/image_rect_raw` and assumes a 640x480 or similar FOV suitable for thresholding.
- **Service Dependency**: `sit.py` and `stand.py` require the `/cyberdog/motion_result_cmd` service to be available and listening.
- **ROS2 Spinning**: All nodes use `rclpy.spin()` or `rclpy.spin_once()` appropriately. Ensure no other node is publishing to the same topics/services to avoid conflicts.

## 🤝 Contributing
This repository serves as a learning foundation. Feel free to refactor modules, add custom PID controllers for smoother motion, or extend the vision pipeline for multi-object tracking.

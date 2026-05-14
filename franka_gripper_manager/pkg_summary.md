# Package Summary: franka_gripper_manager

### 核心功能定位
该包是 GELLO 系统的**执行终点**。它负责监听手柄发送的 0.0-1.0（开合百分比）信号，并将其转化为特定夹爪硬件能够识别的 Action 指令。

### 文件树结构
```text
franka_gripper_manager/
├── config/              # 夹爪配置
├── franka_gripper_manager/
│   ├── franka_gripper_client.py
│   └── robotiq_gripper_client.py
├── launch/              # 区分硬件的启动文件
└── package.xml
```

### 使用示例与运行流程

#### **运行前准备**
1. 确定你物理连接的是 Franka 原生夹爪还是 Robotiq。
2. 确保手柄端已经启动。

#### **示例 1：使用 Franka 原生夹爪 (Franka Hand)**
```bash
ros2 launch franka_gripper_manager franka_gripper_client.launch.py config_file:=example_fr3_config_franka_hand.yaml
```
- **依赖**：需要 `franka_gripper` 官方节点已在运行（通常在 `franka.launch.py` 中一同启动）。
- **流程**：启动后会先执行 `Homing`（自动开合一次以检测量程）。

#### **示例 2：使用 Robotiq 2F-85 夹爪**
```bash
ros2 launch franka_gripper_manager robotiq_gripper_controller_client.launch.py config_file:=example_fr3_duo_config_robotiq.yaml
```
- **依赖**：需要本地安装了 `robotiq_driver` 并正确连接 USB 串口。

### 协同关系
- **输入**：订阅话题 `gripper/gripper_client/target_gripper_width_percent`。
- **输出**：调用 ROS 2 Action (`Move.Action` 或 `GripperCommand.Action`)。
- **重要提示**：如果发现夹爪不动，请检查主端发布的话题名是否带了命名空间（如 `/left/gripper/...`），如果有，需在 Launch 时同步传入对应的 `namespace` 参数。

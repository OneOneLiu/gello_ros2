# Package Summary: franka_gello_state_publisher

### 核心功能定位
该包是 GELLO 系统的**数据源**。它负责通过串口读取 Dynamixel 舵机的状态，经过数学转换（标定），将手柄的物理姿态发布为标准的 ROS 2 消息。

### 文件树结构
```text
franka_gello_state_publisher/
├── config/              # 硬件配置文件 (端口、偏移量、PID参数)
├── franka_gello_state_publisher/
│   ├── dynamixel/       # 舵机底层驱动
│   ├── gello_hardware.py # 核心硬件抽象层 (坐标转换数学逻辑)
│   ├── gello_publisher.py # ROS 2 节点入口
│   └── gello_parameter_config.py # 参数定义
├── launch/              # 启动文件 (main.launch.py)
└── package.xml
```

### 功能详解
1. **核心必备功能**：Joint State 发布、数学标定、增量式运动追踪。
2. **次要/增强功能**：虚拟弹力反馈（Haptic）、动态参数重配置。

### 使用示例与运行流程

#### **运行前准备**
1. 确认 U2D2/OpenRB 已插入并获得权限：`sudo chmod 666 /dev/ttyUSB0`。
2. 在 `config/franka_gello_single.yaml` 中将 `com_port` 修改为 `ls /dev/serial/by-id/` 查看到的 ID。

#### **示例 1：启动单臂手柄 (默认)**
```bash
ros2 launch franka_gello_state_publisher main.launch.py config_file:=franka_gello_single.yaml
```
- **效果**：发布 `/gello/joint_states` 话题。
- **依赖**：无，作为系统的最上游启动。

#### **示例 2：启动双臂手柄 (Bimanual)**
```bash
ros2 launch franka_gello_state_publisher main.launch.py config_file:=franka_gello_duo.yaml
```
- **效果**：同时启动两个节点，分别发布 `/left/gello/joint_states` 和 `/right/gello/joint_states`。

### 协同关系
- **下游包**：`franka_fr3_arm_controllers` 必须监听此包发布的话题才能获得目标位姿。
- **启动顺序**：**必须第一个启动**。如果手柄不在线，控制器启动时会因为收不到初始位姿而报错退出。

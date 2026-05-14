# Package Summary: franka_fr3_arm_controllers

### 核心功能定位
该包是 GELLO 系统的**大脑（控制器）**。它作为一个 `ros2_control` 插件运行，负责接收手柄指令，并根据阻抗控制算法计算 Franka 机器人的**实时力矩指令**。

### 文件树结构
```text
franka_fr3_arm_controllers/
├── config/              # 控制器参数 (k_gains, d_gains 刚度阻尼系数)
├── include/
│   └── joint_impedance_controller.hpp
├── launch/
│   ├── franka.launch.py # 底层驱动启动 (libfranka)
│   └── franka_fr3_arm_controllers.launch.py # 控制器逻辑启动
├── src/
│   ├── joint_impedance_controller.cpp
│   └── motion_generator.cpp
└── package.xml
```

### 功能详解
1. **核心必备功能**：关节阻抗控制 (Impedance Control)、启动轨迹平滑 (MotionGenerator)。
2. **次要/增强功能**：动态刚度调节。

### 使用示例与运行流程

#### **运行前准备**
1. 确保机器人处于 Execution 模式，且网络已打通。
2. 确保 `franka_gello_state_publisher` 已经启动并正常发布 `/gello/joint_states`。

#### **示例 1：启动单臂控制**
```bash
# 只需要一个命令，它会自动调用 franka.launch.py 并加载控制器
ros2 launch franka_fr3_arm_controllers franka_fr3_arm_controllers.launch.py robot_config_file:=example_fr3_config.yaml
```
- **关键点**：请先在 `config/example_fr3_config.yaml` 中配置正确的 `robot_ip`。
- **依赖**：必须确保工作空间中有 `franka_description` 模型包。

#### **示例 2：双臂控制 (需配合命名空间)**
```bash
# 需要在启动时指定 robot_ip 和对应的命名空间
ros2 launch franka_fr3_arm_controllers franka_fr3_arm_controllers.launch.py ns:=left
```

### 协同关系
- **输入**：订阅 `/gello/joint_states` 话题。
- **输出**：通过 `ros2_control` 向机器人发送力矩指令。
- **同步逻辑**：启动时会进入 `initializeMotionGenerator_` 状态，等待手柄的第一个有效包。如果 10 秒没收到包，会打印警告提示。

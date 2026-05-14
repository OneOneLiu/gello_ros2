# GELLO ROS 2 部署与数据采集速查表 (Deployment Checklist)

本文档将“控制机器人”与“录制模仿学习数据”的整个流程浓缩为三个明确的阶段。请在真机作业前严格按照此检查表核对。

## 阶段一：环境与配置文件准备 (Preparation)

在启动任何节点之前，必须确认以下两个配置文件的正确性。

> **重要提示**：任何配置文件的修改，都必须重新编译后才会生效：`colcon build` -> `source install/setup.bash`

### 1. 手柄标定配置 (GELLO Hardware)
*   **目标文件**：`src/franka_gello_state_publisher/config/franka_gello_single.yaml`
*   **必须确认的参数**：
    *   `com_port`: 必须与实际查到的串口 ID 一致（建议使用 `/dev/serial/by-id/...`）。
    *   `assembly_offsets`: **第一次使用前必须标定**。将手柄摆放为 Home 姿态（get_offsets.py里面定义的start_joints），运行 `python3 src/franka_gello_state_publisher/scripts/get_offsets.py --port <YOUR_PORT>` 获取最新值并填入。
    *   `joint_signs`: 必须与您物理安装的电机旋转正方向匹配（默认 `[1, -1, 1, -1, 1, 1, 1]`）。

### 2. 机器人控制配置 (Robot Controller)
*   **目标文件**：`src/franka_fr3_arm_controllers/config/example_fr3_config.yaml`
*   **必须确认的参数**：
    *   `robot_ip`: 您的 Franka 机器人控制箱 IP 地址。
    *   `arm_id`: 默认应为 `"fr3"`，除非您自定义了 URDF。

---

## 阶段二：节点启动顺序 (Launch Sequence)

遥操作对启动顺序有严格要求。请开启三个终端，依次执行（每次新建终端都需先执行 `source install/setup.bash`）：

### 终端 1：启动手柄数据流 (最先启动)
```bash
# 提供目标轨迹和夹爪开合度
ros2 launch franka_gello_state_publisher main.launch.py config_file:=franka_gello_single.yaml
```
*   **验证**：能看到 `Publishing GELLO joint states.` 的提示。

### 终端 2：一键连接机器人并启动控制器
```bash
# 启动底层通讯并加载阻抗控制器 (将自动执行平滑吸附)
ros2 launch franka_fr3_arm_controllers franka_fr3_arm_controllers.launch.py robot_config_file:=example_fr3_config.yaml
```
*   **验证**：机器人会缓慢移动到手柄当前的起始位置，然后进入实时跟随状态。

### 终端 3：启动夹爪执行器
```bash
# 让夹爪开始跟随手柄末端指令
ros2 launch franka_gripper_manager franka_gripper_client.launch.py
```
*   **验证**：夹爪会先进行一次开合自检（Homing），随后跟随手柄实时捏合。

---

## 阶段三：数据采集 (Data Collection)

由于 ROS 2 仓库本身不自带 `.npz` 或 HDF5 保存脚本，你需要使用 ROS 2 原生的 `rosbag2` 工具来录制轨迹，供后续模仿学习（如 Diffusion Policy）训练使用。

### 开启录制 (开启第 4 个终端)
```bash
# 录制手臂状态、夹爪指令（如果你有相机，也可以把相机图像的话题加上）
ros2 bag record -o gello_demo_001 /franka/joint_states /gripper/gripper_client/target_gripper_width_percent
```

**采集建议**：
1.  `/franka/joint_states` 记录的是机器人**真实的**当前状态（而不是手柄的目标状态），这正是模仿学习模型所需要的 Observation。
2.  `/gripper/...` 记录的是夹爪的操作指令（Action）。
3.  录制结束后按 `Ctrl+C` 停止，它会在当前目录下生成一个 `gello_demo_001` 文件夹（SQLite3 格式数据库），后续你可以用 Python 脚本轻松将其转为模型所需的 HDF5 或 Zarr 格式。

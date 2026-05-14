# GELLO ROS 2 启动总指南 (Master Launch Guide)

本指南汇总了 `ros2/src` 下三个功能包的协同工作流程，涵盖了从单臂到双臂的不同测试场景。

---

## 0. 环境准备 (必做)
在执行任何命令前，请确保：
1. **串口权限**：`sudo chmod 666 /dev/ttyUSB*`（针对 U2D2 或 OpenRB）。
2. **网络通讯**：能够 `ping` 通机器人控制器的 IP。
3. **工作空间已 Source**：`source install/setup.bash`。

---

## 1. 场景一：单臂真机遥操作 (标准流程)
这是最基础的模式。请按照以下**三个终端**的顺序启动：

### **终端 1：启动手柄驱动 (Publisher)**
```bash
ros2 launch franka_gello_state_publisher main.launch.py config_file:=franka_gello_single.yaml
```
*   **作用**：读取手柄位置并发布。如果没有它，后续控制器会因为找不到目标位姿而报错。

### **终端 2：一键启动机器人端 (Hardware + Controller)**
```bash
# 建议先根据实际情况修改 config/example_fr3_config.yaml 中的 robot_ip
ros2 launch franka_fr3_arm_controllers franka_fr3_arm_controllers.launch.py robot_config_file:=example_fr3_config.yaml
```
*   **注意**：此命令会自动调用 `franka.launch.py`。请确保您的工作空间中包含并编译了 `franka_ros2` 仓库中的 `franka_description` 包，否则会报错 `robot_description` 未发布。

### **终端 3：启动夹爪管理器**
```bash
# Franka 原生夹爪
ros2 launch franka_gripper_manager franka_gripper_client.launch.py
```
*   **关键点**：控制器启动后，机器人会先平滑移动到手柄位置。

---

## 2. 场景二：双臂协同遥操作 (Bimanual)
此模式需要两套手柄和两台机器人，核心在于**命名空间 (Namespace)**。

### **终端 1：启动双臂手柄**
```bash
ros2 launch franka_gello_state_publisher main.launch.py config_file:=franka_gello_duo.yaml
```
*   **结果**：产生 `/left/gello/joint_states` 和 `/right/gello/joint_states`。

### **终端 2 & 3：分别启动两台机器人的驱动**
需要指定不同的 IP 和命名空间（假设已在 launch 中配置支持 ns）：
```bash
ros2 launch franka_fr3_arm_controllers franka.launch.py robot_ip:=<左臂IP> arm_id:=fr3_left
ros2 launch franka_fr3_arm_controllers franka.launch.py robot_ip:=<右臂IP> arm_id:=fr3_right
```

---

## 3. 场景三：仅可视化调试 (不接真机)
如果你只想测试手柄数据是否正常，或者在 Rviz 中看模型动。

### **命令：**
1. 启动手柄发布者（见场景一）。
2. 启动一个简单的 Rviz 并在其配置中订阅 `/gello/joint_states`。
*   **提示**：此时不需要启动 `franka_fr3_arm_controllers`，因为它必须依赖真机硬件。

---

## 4. 故障排查 (Troubleshooting)

| 现象 | 可能原因 | 解决办法 |
| :--- | :--- | :--- |
| **控制器启动直接退出** | 手柄数据未发布 | 检查终端 1 的串口号和 ID 是否匹配。 |
| **机器人剧烈震动** | 刚度 `k_gains` 过大 | 在 `franka_fr3_arm_controllers/config/` 下调小增益。 |
| **夹爪不跟随** | 命名空间不匹配 | 检查夹爪管理器订阅的话题名是否带有 `/left` 或 `/right` 前缀。 |
| **无法打开串口** | 权限不足或被占用 | 重新执行 `chmod`，并确认没有其他 Python 脚本占用该串口。 |

---

## 5. 常用参数对照表

| 参数名 | 所在文件 | 说明 |
| :--- | :--- | :--- |
| `com_port` | `franka_gello_state_publisher/config/*.yaml` | 手柄的 USB 路径 ID。 |
| `robot_ip` | `franka_fr3_arm_controllers/launch/franka.launch.py` | Franka 控制箱 IP。 |
| `assembly_offsets` | `franka_gello_state_publisher/config/*.yaml` | 决定了手柄的“零点”位置。 |

# GELLO 遥操作框架避坑指南与使用总结

这份文档总结了在真机上部署和调试 GELLO 遥操作框架（基于 ROS 2）时的核心经验和常见踩坑点。在部署前请务必仔细阅读。

## 1. 硬件标定与对齐 (Calibration)
> **结论：`get_offsets.py` 不是“拿来就能用”的，必须结合实际硬件核对参数！**

*   **初始姿态必须对齐**：运行标定脚本前，务必手动将 GELLO 手柄摆放到与脚本内部定义的 `start_joints` **完全一致**的姿态（通常是类似倒 L 型的 Home 姿态），否则算出的 offset 是完全错乱的。
*   **认准电机正负号 (`joint_signs`)**：电机的安装方向必须与实际匹配，切忌盲目使用默认值。
*   **夹爪行程因人而异**：默认脚本假设夹爪从开到合的行程是 `-1.22` 弧度，但实际物理阻挡可能在 `1.0` 左右。**必须确认夹爪的真实闭合/张开阈值**，再填入 YAML 的 `gripper_range_rad` 中，否则夹爪永远达不到 0% 或 100%。

## 2. 调试安全性建议
*   **方向验证方法**：如果不确定 `joint_signs` 是否填反了，可以轻推手柄观察真机运动方向（例如：手柄往上掰，真机却往下走，说明该轴符号反了）。
*   **无伤测试法**：在不确定坐标映射是否完美前，**绝对不要直接上机运行阻抗控制**。建议先单独运行 Publisher 算出数据，然后在 **Franka Desk** 官方管理界面中可视化检查计算出的目标关节角是否合理，确认安全后再下发指令。

## 3. 部署与启动极简流程
*   **一键启动**：完全不需要分别启动底层的驱动 Launch。只需配置好 `config` 目录下的 yaml 文件，然后**只启动这一个 Launch** 即可：
    ```bash
    ros2 launch franka_fr3_arm_controllers franka_fr3_arm_controllers.launch.py robot_config_file:=example_fr3_config.yaml
    ```
    *(它内部已经自动包含了必须的 `franka.launch.py`)*

## 4. 已知 Issue 与解决办法

### Issue 1: C++ 控制器报错崩溃
*   **现象**：启动控制器时提示 `k_alpha` 未声明。
*   **原因**：原版代码的 `joint_impedance_controller.cpp` 中漏掉了 `k_alpha` 的参数声明。
*   **解决**：必须在源码的 `on_init()` 函数中补上 `auto_declare<double>("k_alpha", 1.0);` 并重新编译。

### Issue 2: 启动时报错 Broadcaster 激活失败
*   **现象**：偶尔在终端出现如下红字报错：
    ```text
    [ERROR] [controller_manager]: Unable to activate controllers: [ joint_state_broadcaster ]
    [ERROR] [spawner_joint_state_broadcaster]: Failed to activate controller
    ```
*   **原因**：ROS 2 Controller Manager 生命周期加载时的偶发时序问题。
*   **解决**：**直接 `Ctrl+C` 关掉重新启动 Launch 即可**，一般第二次就能正常加载。

### Issue 3: 夹爪动作存在明显迟滞 (未完全解决)
*   **现象**：手臂可以快速极低延迟随动，但夹爪按下后需要等待 1~2 秒，真机手爪才会响应开合。
*   **原因**：ROS 2 Action 通信机制默认是阻塞式的，不支持底层的高频连续话题控制。*(注：可通过在客户端重写异步抢占逻辑进行一定程度的缓解，但基础通信层面的差异依然存在)*。

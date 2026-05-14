# gello_software 仓库分析报告：模块详解 (modules.md)

**跨文件一致性说明**：
本文件中的模块名称与 `summary.md` 数据流图中的节点名称完全一致。

---

## GelloAgent_主端驱动

**与顶层分析的对应**：对应 `summary.md` 数据流图中的 `GelloAgent_主端驱动` 节点。

**一句话说清它是什么（面向小白）**：
这是一个“翻译官”，它负责从物理手柄的舵机里读出当前转了多少度，并把它转换成电脑能理解的标准弧度数值。

**抽象概念落地说明**：
| 抽象表达 | 代码里实际是什么 | 对应代码位置 |
|---------|---------------|------------|
| 代理 (Agent) | 一个实现了 `act()` 方法的类，在这里它简单地返回手柄当前的关节位置 | `gello_agent.py` L111 |
| 主端 (Leader) | 物理上的 GELLO 手柄，代码中由 `DynamixelRobot` 类代表 | `gello_agent.py` L122 |

**输入 / 输出**：
- **输入**：无直接输入（主动从硬件读取）。
- **输出**：类型为 `np.ndarray` 的关节弧度向量，发送给控制循环。

**代码位置**：[gello_agent.py](file:///c:/Users/10943/Documents/opensource/general/gello_software/gello/agents/gello_agent.py) `GelloAgent` 类

---

## 关节映射层_Offset_Sign

**与顶层分析的对应**：对应 `summary.md` 数据流图中的 `关节映射层_Offset_Sign` 节点。

**一句话说清它是什么（面向小白）**：
这是一套数学公式，用来对齐手柄和机器人的动作。比如手柄往左扳，机器人也得往左动，如果反了，就用这个模块修正。

**抽象概念落地说明**：
| 抽象表达 | 代码里实际是什么 | 对应代码位置 |
|---------|---------------|------------|
| 映射公式 | `pos = (raw_joints - offsets) * signs` | `dynamixel.py` L107 |
| 关节偏移 (Offset) | 一个 1D 浮点数数组，用于归一化舵机的零位 | `dynamixel.py` L53 |
| 关节符号 (Sign) | 一个包含 1 或 -1 的数组，决定旋转方向是否反向 | `dynamixel.py` L58 |

**输入 / 输出**：
- **输入**：舵机返回的原始脉冲/弧度值。
- **输出**：对齐后的标准化关节弧度。

**代码位置**：[dynamixel.py](file:///c:/Users/10943/Documents/opensource/general/gello_software/gello/robots/dynamixel.py) `DynamixelRobot.get_joint_state`

---

## ZMQClient_客户端 & ZMQServer_服务端

**与顶层分析的对应**：对应 `summary.md` 中的网络通讯节点。

**一句话说清它是什么（面向小白）**：
这是一根“隐形的网线”，让控制程序可以运行在笔记本上，而机器人驱动运行在另一台电脑（或另一个窗口）上，双方通过网络收发指令。

**输入 / 输出**：
- **Client 输入**：目标关节角度。
- **Client 输出**：通过网络发送的序列化（Pickle）数据包。
- **Server 输入**：接收到的网络包。
- **Server 输出**：调用本地机器人驱动执行动作。

**核心实现**：
- 使用 `zmq.REQ` (请求) 和 `zmq.REP` (响应) 模式，确保每一条动作指令都有确认反馈。

**代码位置**：[robot_node.py](file:///c:/Users/10943/Documents/opensource/general/gello_software/gello/zmq_core/robot_node.py) `ZMQClientRobot` 和 `ZMQServerRobot` 类

---

## 机器人执行接口_Robot_Protocol

**与顶层分析的对应**：对应 `summary.md` 中的 `机器人执行接口_Robot_Protocol` 节点。

**一句话说清它是什么（面向小白）**：
这是一份“标准合同”，规定了所有机器人驱动必须提供哪些功能（如“获取当前位置”、“去到目标位置”），不管是什么牌子的机器人。

**抽象概念落地说明**：
| 抽象表达 | 代码里实际是什么 | 对应代码位置 |
|---------|---------------|------------|
| 协议 (Protocol) | Python 的 `typing.Protocol` 基类，定义了必须实现的虚函数 | `robot.py` L7 |

**代码位置**：[robot.py](file:///c:/Users/10943/Documents/opensource/general/gello_software/gello/robots/robot.py) `Robot` 类

---

## 控制循环_Control_Loop

**与顶层分析的对应**：对应 `summary.md` 中的 `控制循环_Control_Loop` 节点。

**一句话说清它是什么（面向小白）**：
这是整个系统的心脏，它在一个死循环里不停地跳动：看一眼手柄在哪 -> 告诉机器人去哪 -> 等待极短时间 -> 重复。

**关键设计选择**：
- **平滑启动**：在 `run_env.py` 中，通过 `np.linspace` 在起始位置和手柄位置间插值，防止机器人开机时突然甩动。
- **频率控制**：通过 `time.sleep` 或环境步进确保控制频率（如 100Hz）稳定。

**代码位置**：[control_utils.py](file:///c:/Users/10943/Documents/opensource/general/gello_software/gello/utils/control_utils.py) `run_control_loop` 函数

---

## 数据保存器_SaveInterface

**与顶层分析的对应**：对应 `summary.md` 中的 `数据保存器_SaveInterface` 节点。

**一句话说清它是什么（面向小白）**：
这是一个“录像机”，当你按下键盘上的 'S' 键时，它就开始把每秒钟机器人看到的画面和做的动作存到硬盘里。

**输入 / 输出**：
- **输入**：当前的观测字典（包含图像、关节角度等）和动作向量。
- **输出**：存储在本地 `data/` 目录下的 `.npz` 文件和图像文件。

**代码位置**：[control_utils.py](file:///c:/Users/10943/Documents/opensource/general/gello_software/gello/utils/control_utils.py) `SaveInterface` 类

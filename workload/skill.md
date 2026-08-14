---
name: workload
description: Read all customer materials and scattered requirements, produce a bilingual Chinese-English PRD, and generate a traceable development man-hour quotation with risk analysis.
disable-model-invocation: true
---

# Development Man-Hour Quotation Skill / 研发工时报价 Skill

This skill converts complete customer materials and fragmented conversation requirements into an implementation-ready bilingual Chinese-English PRD, a detailed man-hour quotation, and a risk assessment. Customer-provided materials are the primary source of truth.

## 1. Quotation Basis / 报价依据

### Required analysis / 必须分析

1. Read every accessible customer-provided material before preparing the PRD or quotation. This includes PRD and requirement documents, Word/PDF files, PPT/PPTX presentations, spreadsheets, tables, CSV files, images, screenshots, flowcharts, UI drafts, source code, configuration, API definitions, logs, schematics, wiring diagrams, pin tables, BOMs, and all relevant fragmented conversation messages.
2. Extract requirements, roles, workflows, data, interfaces, hardware connections, operating environments, constraints, deliverables, assumptions, conflicts, and unknowns from every source. For images, PPT, diagrams, and schematics, analyze visible text and the relationships shown by layout, arrows, links, tables, pins, and annotations.
3. Do not fabricate requirements, interfaces, quantities, schedules, or man-hours. Clearly label inferred content, source conflicts, unreadable files, and items that require customer confirmation.
4. Produce a Chinese-English bilingual PRD before quotation. Chinese and English requirements, scope, priorities, and acceptance criteria must be equivalent.
5. Each priced work item must be traceable to a confirmed PRD requirement, an explicitly labeled assumption, or an identified risk reserve.

### Mandatory scope recognition / 必须纳入识别范围

If any customer material or conversation includes the following technology, function, or integration requirement, it must be included as an independent quotation scope. Do not omit it from the detailed man-hour table, summary, deliverables, testing, or risk analysis:

- Wi-Fi / WiFi: provisioning, connection management, network failure recovery, security, protocol/API integration, and wireless verification as applicable.
- Camera / 摄像头: camera driver, interface and power integration, image pipeline, storage/transmission, performance validation, and privacy/security considerations as applicable.
- Bluetooth / 蓝牙: BLE or Classic Bluetooth protocol selection, advertising/scanning, pairing/bonding, GATT or data protocol, reconnection, interoperability testing, and security as applicable.
- Linux system / Linux 系统: BSP/board bring-up, boot flow, kernel/device driver, root filesystem, application/service management, network, logs, packaging, stability testing, and deployment as applicable.
- Display / 屏幕: display hardware interface, driver, touch/input, backlight, resolution/layout adaptation, UI interaction, display reliability, and validation as applicable.
- LVGL: porting, display/input adaptation, UI page implementation, navigation/state management, resource management, performance/memory optimization, multilingual text, and UI testing as applicable.
- RTOS: platform setup, task/thread architecture, synchronization, timers, queues/events, watchdog, memory management, fault recovery, logs, real-time validation, and stress testing as applicable.

If more than one of the above is present, estimate their integration, compatibility, joint debugging, and system-level validation separately; do not merely add isolated driver hours.

### PRD requirements / PRD 输出要求

The PRD must include, in Chinese followed immediately by equivalent English:

- Document overview and complete source inventory, including authority/version and unreadable-material limitations
- Problem statement, goals, non-goals, users, roles, scenarios, and workflows
- Numbered functional requirements with priority, source traceability, business rules, inputs/outputs, interfaces, and measurable acceptance criteria
- Extensive bilingual user stories
- Non-functional requirements and constraints, including performance, reliability, security, compliance, environment, power, communication, and safety where applicable
- Data, APIs/protocols, UI interaction, state transitions, and hardware interfaces/connections
- Implementation decisions supported by customer materials or the existing codebase
- Testing and acceptance decisions based on externally observable behavior
- Conflicts, assumptions, open questions, out-of-scope items, and bilingual glossary

## 2. Department Definition / 部门英文定义

| 中文部门 | Department (EN) |
| --- | --- |
| 系统工程 | System Engineering |
| 硬件工程 | Hardware Engineering |
| 固件工程 | Firmware Engineering |
| Linux/应用工程 | Linux and Application Engineering |
| UI工程 | UI Engineering |
| 集成工程 | Integration Engineering |
| 测试工程 | Test Engineering |
| 项目管理 | Project Management |

### Pricing rules / 报价规则

- Estimate work by independent, deliverable-oriented work packages, including requirement analysis, architecture, hardware, software, UI, integration, testing, documentation, and project coordination where applicable.
- Include requirement review, interface definition, development, unit/module verification, integration, system validation, issue closure, and delivery documentation for every confirmed scope.
- Use the existing `Detailed Man-Hour Table / 详细工时报价表` structure without modifying its title, columns, or existing rows. Add project-specific work items only when required by the analyzed source materials.
- Keep item descriptions bilingual, identify the responsible department, and calculate hours in the `Hours (h)` column.
- Summaries and commercial recommendations must be recalculated from the final detailed table. Never retain example-project totals for a different customer project.
- Separate confirmed work hours from contingency/reserve hours. Explain the trigger conditions for every reserve.

### Risk assessment requirements / 潜在风险点输出要求

Generate a standalone bilingual `Potential Risks / 潜在风险点` section for every quotation. Sort risks from easy to difficult based on implementation uncertainty, integration dependency, safety impact, verification difficulty, and likelihood of rework.

For each risk, include:

| Risk Level / 风险等级 | Risk Description / 风险描述 | Source or Trigger / 来源或触发条件 | Impact / 影响 | Mitigation / 应对措施 | Quotation Impact / 对报价影响 |
| --- | --- | --- | --- | --- | --- |

- Use an explicit progression such as **Easy / 简单**, **Medium / 中等**, **Hard / 困难**, and **Critical / 高风险**. Do not assign a level without explanation.
- Cover generic risks only when they are relevant to the sources, such as incomplete requirements, missing technical documents, protocol ambiguity, component availability, hardware design revision, first-board bring-up, multi-module integration, performance limits, environmental interference, safety/compliance, and customer-side dependency.
- For Wi-Fi, camera, Bluetooth, Linux, display, LVGL, or RTOS scope, identify their specific integration, performance, resource, compatibility, security, stability, and verification risks when present.
- Link each risk to a mitigation action, owner or dependency where known, and a clear statement of whether it is included in base hours, contingency hours, or excluded pending clarification.
- Never hide high-risk assumptions inside a total. If a risk cannot be priced reliably, list it as an open quotation condition instead of inventing a contingency value.

## 3. Detailed Man-Hour Table / 详细工时报价表

| No. | Parent Category (EN) | 父类功能块 | Sub Category (EN) | 子类明细项 | Description (EN) | 说明（中文） | Department (EN) | Hours (h) |
| --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| 1 | Requirements Freeze and Interface Definition | 需求冻结与接口定义 | PRD Review | 梳理 PRD | Review product goals, system boundaries, safety logic, and out-of-scope items from PRD | 梳理 PRD 中的产品目标、系统边界、安全逻辑和范围外内容 | System Engineering | 6 |
| 2 | Requirements Freeze and Interface Definition | 需求冻结与接口定义 | Technical Manual Review | 梳理技术手册 | Review execution manual, architecture, module responsibilities, and interface constraints | 梳理研发执行版中的执行流程、模块职责和接口约束 | System Engineering | 6 |
| 3 | Requirements Freeze and Interface Definition | 需求冻结与接口定义 | Existing Board Reference Review | 梳理现有测试板资料 | Review existing test board BOM, Gerber, assembly and placement references | 梳理现有测试板 BOM、Gerber、装配图、贴片位号等参考资料 | System Engineering | 4 |
| 4 | Requirements Freeze and Interface Definition | 需求冻结与接口定义 | IO Resource Planning | ESP32-S3 资源规划 | Allocate ESP32-S3 GPIO, communication buses, control signals, debug resources, and reserve pins | 规划 ESP32-S3 的 GPIO、通信总线、控制信号、调试资源和预留引脚 | System Engineering | 4 |
| 5 | Requirements Freeze and Interface Definition | 需求冻结与接口定义 | Interface Freeze | 冻结关键接口能力 | Freeze radar, motor driver, encoder, limit switch, dimmer, IR remote, key and LED interfaces | 冻结雷达、电机驱动、编码器、限位、调光、IR 遥控、按键和 LED 的接口能力 | System Engineering | 4 |
| 6 | Requirements Freeze and Interface Definition | 需求冻结与接口定义 | Initial Interface List | 输出接口清单初版 | Prepare initial interface list and engineering assumptions for cross-team review | 输出接口清单初版和工程假设，供跨部门评审 | System Engineering | 4 |
| 7 | Hardware Solution Design | 硬件方案设计 | Power Architecture Design | 电源架构设计 | Define 12V input, 5V and 3.3V power rails, budget and protection strategy | 设计 12V 输入、5V 和 3.3V 电源架构、电流预算和保护策略 | Hardware Engineering | 8 |
| 8 | Hardware Solution Design | 硬件方案设计 | Signal Level Definition | 电平与接口制式确认 | Define logic levels, pull-up or pull-down rules, and interface electrical constraints | 确认逻辑电平、上下拉策略和接口电气约束 | Hardware Engineering | 6 |
| 9 | Hardware Solution Design | 硬件方案设计 | ESD and Protection Design | 保护与抗干扰方案 | Plan ESD, reverse polarity protection, filtering, and anti-interference strategy | 规划 ESD、防反接、滤波和抗干扰方案 | Hardware Engineering | 6 |
| 10 | Hardware Solution Design | 硬件方案设计 | Debug Interface Planning | 下载调试接口设计 | Plan UART download, reset, boot, and JTAG debug interfaces | 规划 UART 下载、复位、启动和 JTAG 调试接口 | Hardware Engineering | 4 |
| 11 | Hardware Solution Design | 硬件方案设计 | External Module Connection Review | 外设连接方式确认 | Confirm connection method for radar, encoder, motor driver, limit switch, dimmer, IR receiver, and UI panel | 确认雷达、编码器、电机驱动、限位、调光、IR 接收头和面板的连接方式 | Hardware Engineering | 4 |
| 12 | Hardware Solution Design | 硬件方案设计 | Design Review Preparation | 硬件方案评审准备 | Prepare hardware architecture review materials and update risks | 准备硬件方案评审资料并更新风险点 | Hardware Engineering | 4 |
| 13 | Schematic Design | 原理图设计 | MCU Core Circuit | ESP32-S3 主控核心电路 | Design MCU core, power pins, clock, enable, boot, and decoupling circuits | 设计 ESP32-S3 主控核心、电源脚、时钟、使能、启动和去耦电路 | Hardware Engineering | 10 |
| 14 | Schematic Design | 原理图设计 | Power Circuit Design | 电源电路设计 | Design 12V input, DC-DC or LDO stages, filtering and test points | 设计 12V 输入、电源转换、滤波和测试点电路 | Hardware Engineering | 8 |
| 15 | Schematic Design | 原理图设计 | Debug and Download Circuit | 下载与调试电路 | Design UART download, reset, boot, and JTAG related circuits | 设计 UART 下载、复位、启动和 JTAG 相关电路 | Hardware Engineering | 4 |
| 16 | Schematic Design | 原理图设计 | Radar Interface Circuit | 激光雷达接口电路 | Design power and communication interface for customer laser radar module | 设计客户激光雷达模组的供电和通信接口电路 | Hardware Engineering | 6 |
| 17 | Schematic Design | 原理图设计 | Motor Driver Control Circuit | 电机驱动控制电路 | Design enable, direction, PWM and protection related circuits for motor driver interface | 设计电机驱动接口的使能、方向、PWM 和保护相关电路 | Hardware Engineering | 6 |
| 18 | Schematic Design | 原理图设计 | Encoder and Limit Interface Circuit | 编码器与限位接口电路 | Design encoder interface, limit switch input, debounce and filtering circuits | 设计编码器接口、限位输入、去抖和滤波电路 | Hardware Engineering | 6 |
| 19 | Schematic Design | 原理图设计 | Dimmer Control Circuit | 调光控制接口电路 | Design dimmer control output based on current baseline interface assumptions | 按当前基线方案设计调光控制输出接口电路 | Hardware Engineering | 4 |
| 20 | Schematic Design | 原理图设计 | IR Remote and Local UI Circuit | IR 遥控与本地交互电路 | Design IR receiver, keys, LEDs and related interface circuits | 设计 IR 接收、按键、LED 及相关接口电路 | Hardware Engineering | 4 |
| 21 | Schematic Design | 原理图设计 | Schematic Review and Fix | 原理图评审与修正 | Review schematic consistency and close review issues | 原理图一致性检查并关闭评审问题 | Hardware Engineering | 4 |
| 22 | PCB Design and Manufacturing Data | PCB 设计与生产资料 | Footprint Review | 封装检查与整理 | Review package compatibility, pin mapping, polarity and manufacturing constraints | 检查封装兼容性、引脚映射、极性和生产约束 | Hardware Engineering | 6 |
| 23 | PCB Design and Manufacturing Data | PCB 设计与生产资料 | PCB Placement | PCB 布局设计 | Place MCU, power, interfaces, debug headers and external connectors | 完成 MCU、电源、接口、调试口和连接器布局设计 | Hardware Engineering | 16 |
| 24 | PCB Design and Manufacturing Data | PCB 设计与生产资料 | PCB Routing | PCB 布线设计 | Route power, control, communication and sensor signals with noise isolation considerations | 完成电源、控制、通信和传感信号布线，并考虑噪声隔离 | Hardware Engineering | 20 |
| 25 | PCB Design and Manufacturing Data | PCB 设计与生产资料 | Silkscreen and Test Point Optimization | 丝印与测试点优化 | Add connector labels, polarity marks, key test points and service marks | 增加连接器标识、极性标识、关键测试点和维修标识 | Hardware Engineering | 4 |
| 26 | PCB Design and Manufacturing Data | PCB 设计与生产资料 | DRC and ERC Closure | ERC/DRC 问题关闭 | Run design rule checks and close layout review issues | 执行 ERC/DRC 并关闭布局审查问题 | Hardware Engineering | 6 |
| 27 | PCB Design and Manufacturing Data | PCB 设计与生产资料 | BOM and Output File Preparation | BOM 与生产文件整理 | Prepare BOM, Gerber, drill, pick and place and version release package | 整理 BOM、Gerber、钻孔、贴片坐标和版本发版资料 | Hardware Engineering | 8 |
| 28 | Firmware Platform and Basic Drivers | 底层框架与基础驱动 | Project Setup | 工程搭建 | Build ESP32-S3 firmware project structure, compilation environment and version baseline | 搭建 ESP32-S3 固件工程结构、编译环境和版本基线 | Firmware Engineering | 6 |
| 29 | Firmware Platform and Basic Drivers | 底层框架与基础驱动 | Safe Boot State | 安全态启动框架 | Implement boot-safe default outputs for motor and heating channels | 实现上电默认安全态，确保电机和加热输出先处于安全状态 | Firmware Engineering | 6 |
| 30 | Firmware Platform and Basic Drivers | 底层框架与基础驱动 | Peripheral Driver Basics | 基础外设驱动 | Implement GPIO, UART, I2C, PWM, timer and watchdog basic drivers | 实现 GPIO、UART、I2C、PWM、定时器、看门狗等基础驱动 | Firmware Engineering | 10 |
| 31 | Firmware Platform and Basic Drivers | 底层框架与基础驱动 | NVS and Parameter Framework | 参数存储框架 | Implement non-volatile storage for parameters and default configuration loading | 实现参数非易失性存储和默认配置加载框架 | Firmware Engineering | 6 |
| 32 | Firmware Platform and Basic Drivers | 底层框架与基础驱动 | Runtime Diagnostics Framework | 运行诊断框架 | Implement runtime diagnostics for initialization, events and faults | 实现运行诊断框架，覆盖初始化、事件和故障 | Firmware Engineering | 4 |
| 33 | Laser Radar Integration | 激光雷达模组对接 | Protocol Review | 协议资料梳理 | Review radar protocol, frame format, communication timing and data validity rules | 梳理雷达协议、帧格式、通信时序和数据有效性规则 | Firmware Engineering | 8 |
| 34 | Laser Radar Integration | 激光雷达模组对接 | Communication Driver | 通信驱动开发 | Implement low-level communication driver for customer-provided laser radar module | 开发客户激光雷达模组的底层通信驱动 | Firmware Engineering | 10 |
| 35 | Laser Radar Integration | 激光雷达模组对接 | Target Data Parsing | 目标数据解析 | Parse target presence, distance, direction and validity status from radar frames | 解析雷达输出中的目标存在、距离、方向和有效状态 | Firmware Engineering | 10 |
| 36 | Laser Radar Integration | 激光雷达模组对接 | Nearest Person Selection | 最近目标选择逻辑 | Implement logic for selecting the nearest target for heater tracking | 实现“选择最近的人作为跟随目标”的逻辑 | Firmware Engineering | 6 |
| 37 | Laser Radar Integration | 激光雷达模组对接 | Timeout and Offline Handling | 超时与失联处理 | Implement timeout detection, communication offline detection and fail-safe transition | 实现超时检测、通信失联判断和故障安全切换 | Firmware Engineering | 6 |
| 38 | Motor, Encoder and Limit Control | 电机/编码器/限位控制 | Motor Control Driver | 电机控制驱动 | Implement motor enable, direction, speed output and stop control | 实现电机使能、方向、速度输出和停止控制 | Firmware Engineering | 10 |
| 39 | Motor, Encoder and Limit Control | 电机/编码器/限位控制 | Angle Sensor Driver | 编码器驱动开发 | Implement angle sensor reading and validity verification logic | 实现角度传感器读取和有效性校验逻辑 | Firmware Engineering | 10 |
| 40 | Motor, Encoder and Limit Control | 电机/编码器/限位控制 | Tracking Control Logic | 跟随控制逻辑 | Convert target direction and current angle into rotation control commands | 将目标方向和当前角度转换成旋转控制命令 | Firmware Engineering | 14 |
| 41 | Motor, Encoder and Limit Control | 电机/编码器/限位控制 | Limit Protection Logic | 限位保护逻辑 | Block dangerous motion direction when limit input is triggered | 当限位触发时阻止危险方向继续动作 | Firmware Engineering | 8 |
| 42 | Motor, Encoder and Limit Control | 电机/编码器/限位控制 | Motion Timeout and Recovery | 动作超时与恢复 | Implement timeout stop, reverse-safe recovery and abnormal exit handling | 实现动作超时停止、安全反向退出和异常恢复处理 | Firmware Engineering | 8 |
| 43 | Motor, Encoder and Limit Control | 电机/编码器/限位控制 | Closed-loop Tuning | 闭环联调优化 | Tune motor response together with angle feedback in bench environment | 在台架环境下结合角度反馈调试电机闭环响应 | Firmware Engineering | 6 |
| 44 | Heating Power Control | 加热调功控制 | Power Model Implementation | 功率模型实现 | Implement linear distance-to-power model with upper and lower limits | 实现带上下限的距离到功率线性模型 | Firmware Engineering | 8 |
| 45 | Heating Power Control | 加热调功控制 | Calibration Parameter Handling | 标定参数处理 | Support configurable Pmin, Pmax, distance threshold and slope parameters | 支持 Pmin、Pmax、距离阈值、斜率等可配置参数 | Firmware Engineering | 6 |
| 46 | Heating Power Control | 加热调功控制 | Dimmer Output Driver | 调光输出驱动 | Implement output control toward dimmer module based on current interface baseline | 基于当前接口基线实现对调光模块的输出控制 | Firmware Engineering | 8 |
| 47 | Heating Power Control | 加热调功控制 | Safety Fallback Handling | 安全降功率处理 | Force heater output to safe level or off in no-target and fault conditions | 在无人或故障状态下强制降功率或关闭输出 | Firmware Engineering | 6 |
| 48 | Heating Power Control | 加热调功控制 | Output Verification | 调光输出验证 | Verify output behavior with simulated or real dimmer load | 结合模拟或真实调光负载验证输出行为 | Firmware Engineering | 4 |
| 49 | IR Remote and Local UI | IR 红外遥控与本地交互 | IR Protocol Matching | IR 遥控协议适配 | Analyze remote control protocol and map received commands | 分析遥控器协议并完成命令映射 | Firmware Engineering | 10 |
| 50 | IR Remote and Local UI | IR 红外遥控与本地交互 | IR Receive and Decode | IR 接收与解码 | Implement infrared receive, decode, debounce and repeat handling | 实现红外接收、解码、去抖和重复码处理 | Firmware Engineering | 10 |
| 51 | IR Remote and Local UI | IR 红外遥控与本地交互 | Key Input Logic | 按键输入逻辑 | Implement local key scan and action mapping | 实现本地按键扫描和动作映射 | Firmware Engineering | 6 |
| 52 | IR Remote and Local UI | IR 红外遥控与本地交互 | LED State Indication | LED 状态指示 | Implement LED indication for power, running mode, heating level and fault | 实现电源、运行模式、功率等级和故障状态的 LED 指示 | Firmware Engineering | 8 |
| 53 | IR Remote and Local UI | IR 红外遥控与本地交互 | UI Behavior Integration | 交互逻辑整合 | Integrate remote and local UI behavior into system state machine | 将遥控和本地交互整合进系统状态机 | Firmware Engineering | 10 |
| 54 | Fault Diagnostics and Service Mode | 故障诊断与服务模式 | Fault Code Definition | 故障码定义 | Define major and minor fault codes and trigger conditions | 定义一级、二级故障码及其触发条件 | Firmware Engineering | 6 |
| 55 | Fault Diagnostics and Service Mode | 故障诊断与服务模式 | Fault Detection and Reporting | 故障检测与上报 | Implement runtime fault detection and status latch | 实现运行时故障检测和状态锁存 | Firmware Engineering | 10 |
| 56 | Fault Diagnostics and Service Mode | 故障诊断与服务模式 | Service Mode Framework | 服务模式框架 | Implement service mode entry and task framework | 实现服务模式入口和任务框架 | Firmware Engineering | 6 |
| 57 | Fault Diagnostics and Service Mode | 故障诊断与服务模式 | Service Test Items | 服务测试项实现 | Implement motor, sensor, dimmer, key and LED test functions in service mode | 在服务模式中实现电机、传感器、调光、按键、LED 测试功能 | Firmware Engineering | 8 |
| 58 | Fault Diagnostics and Service Mode | 故障诊断与服务模式 | Parameter Save and Restore | 参数保存与恢复 | Finalize parameter save, load, reset and recovery behavior | 完成参数保存、读取、恢复默认和异常恢复逻辑 | Firmware Engineering | 6 |
| 59 | Board Bring-up | 板级 Bring-up | Power-On Inspection | 首板上电检查 | Check shorts, power rail correctness and safe startup behavior | 检查短路风险、电源轨正确性和安全启动行为 | Integration Engineering | 6 |
| 60 | Board Bring-up | 板级 Bring-up | Download and Debug Verification | 下载与调试验证 | Verify programming, reset, boot and debug connectivity | 验证烧录、复位、启动和调试链路 | Integration Engineering | 6 |
| 61 | Board Bring-up | 板级 Bring-up | Basic IO Verification | 基础 IO 点亮 | Verify keys, LEDs, communication ports and essential IO functions | 验证按键、LED、通信口和基础 IO 功能 | Integration Engineering | 6 |
| 62 | Board Bring-up | 板级 Bring-up | Peripheral Interface Verification | 外设接口验证 | Verify encoder, limit input, motor control and dimmer output on board level | 板级验证编码器、限位、电机控制和调光输出 | Integration Engineering | 8 |
| 63 | Board Bring-up | 板级 Bring-up | Bring-up Issue Fix Loop | Bring-up 问题闭环 | Analyze and close initial board-level issues with hardware and firmware teams | 联合硬件和固件分析并关闭首板问题 | Integration Engineering | 6 |
| 64 | Integrated System Validation | 整机联调与功能验证 | Radar Integration Validation | 雷达联调验证 | Verify stable communication and target output from laser radar module | 验证激光雷达模组通信稳定性和目标输出正确性 | Test Engineering | 10 |
| 65 | Integrated System Validation | 整机联调与功能验证 | Rotation Mechanism Validation | 旋转机构联调 | Verify motor, angle feedback and limit protection in actual mechanism | 在真实机构上验证电机、角度反馈和限位保护 | Test Engineering | 12 |
| 66 | Integrated System Validation | 整机联调与功能验证 | Tracking Function Validation | 跟人功能验证 | Verify nearest-target selection and automatic tracking behavior | 验证最近目标选择和自动跟人转向功能 | Test Engineering | 8 |
| 67 | Integrated System Validation | 整机联调与功能验证 | Heating Follow-up Validation | 距离调功验证 | Verify heating power follows distance change correctly | 验证功率随距离变化的调节行为是否正确 | Test Engineering | 8 |
| 68 | Integrated System Validation | 整机联调与功能验证 | Fault Protection Validation | 故障保护验证 | Verify fail-safe behavior under radar loss, sensor fault, limit trigger and restart conditions | 验证雷达失联、传感异常、限位触发、重启等场景下的保护动作 | Test Engineering | 10 |
| 69 | Integrated System Validation | 整机联调与功能验证 | Long-Run Stability Validation | 长时间稳定性验证 | Run long-duration tests and observe reset, freeze, overheating or output abnormalities | 做长时间运行测试，观察复位、死机、过热和输出异常 | Test Engineering | 8 |
| 70 | Deliverables and Documentation | 交付文档整理 | Interface Table Finalization | 最终接口表整理 | Finalize interface table for production, firmware and maintenance reference | 整理最终接口表，供生产、固件和售后使用 | System Engineering | 6 |
| 71 | Deliverables and Documentation | 交付文档整理 | Programming Guide | 烧录说明整理 | Prepare firmware flashing, boot mode and version description document | 整理固件烧录、启动模式和版本说明文档 | System Engineering | 6 |
| 72 | Deliverables and Documentation | 交付文档整理 | Test Report Compilation | 测试报告整理 | Compile board-level and system-level test records and conclusions | 汇总板级与整机测试记录和结论 | System Engineering | 6 |
| 73 | Deliverables and Documentation | 交付文档整理 | Open Issue List | 开放问题清单 | Prepare unresolved issues and future change recommendation list | 整理遗留问题和后续变更建议清单 | System Engineering | 6 |
| 74 | Project Coordination and Reviews | 项目沟通与评审 | Kickoff and Requirement Review | 启动会与需求评审 | Organize kickoff and cross-team requirement review activities | 组织启动会和跨部门需求评审活动 | Project Management | 6 |
| 75 | Project Coordination and Reviews | 项目沟通与评审 | Stage Review Coordination | 阶段评审协调 | Coordinate schematic, PCB, firmware and test review milestones | 协调原理图、PCB、固件和测试阶段评审节点 | Project Management | 8 |
| 76 | Project Coordination and Reviews | 项目沟通与评审 | Issue and Change Tracking | 问题与变更跟踪 | Track project issues, schedule risks and scope changes | 跟踪项目问题、进度风险和需求变更 | Project Management | 6 |
| 77 | Project Coordination and Reviews | 项目沟通与评审 | Customer Technical Communication | 客户技术沟通支持 | Support technical clarification and meeting output alignment | 支持客户技术澄清和会议输出对齐 | Project Management | 4 |

## 4. Summary by Parent Category / 按父类功能块汇总

| No. | Parent Category (EN) | 父类功能块 | Department (EN) | Hours (h) |
| --- | --- | --- | --- | ---: |
| 1 | Requirements Freeze and Interface Definition | 需求冻结与接口定义 | System Engineering | 28 |
| 2 | Hardware Solution Design | 硬件方案设计 | Hardware Engineering | 32 |
| 3 | Schematic Design | 原理图设计 | Hardware Engineering | 52 |
| 4 | PCB Design and Manufacturing Data | PCB 设计与生产资料 | Hardware Engineering | 60 |
| 5 | Firmware Platform and Basic Drivers | 底层框架与基础驱动 | Firmware Engineering | 32 |
| 6 | Laser Radar Integration | 激光雷达模组对接 | Firmware Engineering | 40 |
| 7 | Motor, Encoder and Limit Control | 电机/编码器/限位控制 | Firmware Engineering | 56 |
| 8 | Heating Power Control | 加热调功控制 | Firmware Engineering | 32 |
| 9 | IR Remote and Local UI | IR 红外遥控与本地交互 | Firmware Engineering | 44 |
| 10 | Fault Diagnostics and Service Mode | 故障诊断与服务模式 | Firmware Engineering | 36 |
| 11 | Board Bring-up | 板级 Bring-up | Integration Engineering | 32 |
| 12 | Integrated System Validation | 整机联调与功能验证 | Test Engineering | 56 |
| 13 | Deliverables and Documentation | 交付文档整理 | System Engineering | 24 |
| 14 | Project Coordination and Reviews | 项目沟通与评审 | Project Management | 24 |
|  | Total | 合计 |  | 548 |

## 5. Summary by Department / 按部门汇总

| Department (EN) | 中文部门 | Hours (h) |
| --- | --- | ---: |
| System Engineering | 系统工程 | 52 |
| Hardware Engineering | 硬件工程 | 144 |
| Firmware Engineering | 固件工程 | 240 |
| Integration Engineering | 集成工程 | 32 |
| Test Engineering | 测试工程 | 56 |
| Project Management | 项目管理 | 24 |
| Total | 合计 | 548 |

## 6. Commercial Suggestion / 商务建议

- Internal execution estimate: 548 h
- 对内执行估算：548 小时
- Recommended external quotation: 600 h
- 建议对外报价：600 小时
- Suggested buffer: 52 h for protocol uncertainties, integration deviation, and first-board issue closure
- 建议预留缓冲：52 小时，用于协议细节不一致、联调偏差和首板问题闭环

## 7. Exclusions / 默认不含项

- APP development / 云端 / OTA / Mobile application development
- APP 开发、云端、OTA、移动端功能
- Radar algorithm core development
- 激光雷达算法本体开发
- 220V AC high-voltage board design
- 220V 市电高压上板设计
- Industrial design, enclosure tooling, packaging design
- 工业设计、外壳模具、包装设计
- Certification execution such as EMC or safety certification
- EMC 或安规认证执行

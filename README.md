🏠 Smart Home Full-Stack Project | 智能家居全栈系统
📌 Project Overview | 项目简介
本项目是一个全栈智能家居生态系统，实现了从华为鸿蒙 (HarmonyOS) 硬件感知到移动端 APP 远程控制的完整闭环。作为项目组长，我主导了 5 人团队完成了需求分析、5 层技术架构设计及核心功能开发。

This project is a comprehensive smart home ecosystem, establishing a seamless data link from HarmonyOS hardware sensing to mobile APP remote control. As the Team Leader, I spearheaded a 5-member team through the entire development lifecycle.

🛠️ Tech Stack | 技术栈
项目采用了高标准的工业级技术架构：

Backend (后端): SpringBoot, MyBatisPlus, MySQL, Redis, jjwt (JWT 认证)

Frontend (前端): Vue 2, Uni-app (跨平台移动端开发)

Hardware (硬件): Hi3861 开发板, HarmonyOS (鸿蒙系统驱动), C++

Communication (通信): MQTT 协议 (实现低延迟设备联调)

🌟 Key Features | 项目核心功能
根据功能架构，系统实现了以下三大模块：

Basic Interaction | 基础交互层: 集成智能问答系统，支持多端控制入口（手机 App/大屏监控）。

Device Control | 设备控制层: 实现照明系统分区控制、环境调节（空调/风扇/窗帘）及厨房燃气安全报警。

System Management | 系统管理层: 支持家庭成员权限设置、全屋模式切换（回家/离家）及 24 小时历史数据监测。

📂 Repository Structure | 仓库目录说明
项目资料经过精心脱敏与整理，重点展示工程规范与产品逻辑：

1. 需求设计与数据库: 包含原型文件、数据库 ER 图及 Postman 接口文档。

2. 架构图示: 详细的功能架构图与技术拓扑图。

3. 核心说明 (NEW!): 《App 使用指南》 —— 详细介绍了产品的交互逻辑与操作流程。

4. 答辩资料: 项目展示 PPT 与 本科毕业论文（注：答辩视频因体积过大未上传）。

5. 产品演示: 核心功能截图与 动态 GIF 演示。

6. 工程管理: 详细的项目日志、团队分工计划及进度管理表。

📖 App User Guide | App 使用指南摘要
(建议：在这里贴一张你“使用指南”里的核心截图，比如 APP 首页截图)

为了提升用户体验，本指南详细说明了：

快速配网: 如何通过 MQTT 协议快速绑定鸿蒙硬件设备。

场景联动: 演示了如何设置“土壤湿度低于 30% 自动开启水泵”的智能逻辑。

异常处理: 针对燃气泄漏、人体感应报警的即时推送说明。

注：源码正处于安全脱敏阶段，暂时设为私有。

"Note: The source code is currently undergoing security de-identification and is temporarily set to private."

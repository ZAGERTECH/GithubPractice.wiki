# 🚀 研发协作规范：基于 GitHub Issues 的敏捷工作流

## 1. 背景与理念

为了降低工具切换带来的心智负担，让需求管理离代码更近，我们团队全面采用 **GitHub Issues + GitHub Projects** 作为核心的项目管理工具。
本指南定义了从“需求提出”到“代码上线”的完整生命周期，旨在实现**需求可追溯、进度可视化、状态自动化**。

---

## 2. 议题类型字典 (Issue Types)

团队在组织级别统一配置了以下 11 种 Issue 类型。创建 Issue 时，请务必根据任务性质选择最匹配的 Type，以便于跨仓库的统计与跟进。

### 📌 宏观需求类 (业务驱动)
* **🟣 Epic (史诗)**: 宏大的业务目标或跨版本的核心特性。通常包含多个 Story。
* **🔵 Feature Request (新需求)**: 业务方或产品提出的新想法、新功能请求。
* **⚪ Story (用户故事)**: 从 Epic 或 Feature 拆分出来的、可在单个迭代内交付的独立业务价值。
* **🟡 Change Request (变更请求)**: 针对线上已有功能提出的逻辑修改或优化。

### 🛠️ 执行与任务类 (研发驱动)
* **🔘 Implementation (实现)**: 具体的代码开发任务。通常作为 Story 的子任务 (Sub-issue) 存在。
* **🔘 Test (测试)**: 为保障交付质量而分配的测试任务或自动化脚本编写。
* **🔘 Analysis (调研)**: 开发前的技术方案调研、API 预研 (Spike)。
* **⭕ Task (杂项)**: 日常事务、文档编写、环境配置等非直接业务代码任务。

### 🚨 维护与保障类 (质量驱动)
* **🔴 Problem Request (缺陷)**: 线上或测试环境发现的 Bug 报错、异常行为。
* **🟠 Refactor (重构)**: 偿还技术债，如代码结构优化、依赖库升级。
* **🟤 Enabler (赋能)**: 为后续业务开发做准备的基础设施建设或底层技术铺垫。

---

## 3. 任务拆解与层级管理 (Sub-issues)

我们采用“父子层级”来管理复杂需求，确保颗粒度适中。

* **产品侧：** 负责建立 `Epic`，并向下拆解为多个 `Story`。
* **研发侧：** 认领 `Story` 后，在开发前利用 Issue 右侧的 **Sub-issues** 功能，将原故事拆解为具体的 `Implementation` 和 `Test`。

> **💡 黄金法则：** 任何分配给开发者的单个 Issue，预计工时**不应超过 3 天**。若超过，请强制拆分成更小的 Sub-issues。

---

## 4. 看板状态与自动化流转 (Workflows)

我们通过 GitHub Projects 看板追踪进度。结合敏捷 Scrum 实践，我们定义了以下状态节点，并允许在任何未完成阶段将需求“拒绝（Rejected）”。

### 4.1 状态定义

| 看板状态 (Status) | 角色归属 | 定义与说明 | 流转方式 |
| :--- | :--- | :--- | :--- |
| **⚪ BackLog** | 所有人 | 新创建的 Issue 默认停留地。代表初步的想法或故障上报。 | 新建 Issue 自动进入。 |
| **🎯 Ready For Sprint** | 研发团队 | 需求明确，已分配给研发，准备在当前或下个迭代开干。 | 评审排期后手动移入。 |
| **🏃 In Progress** | 开发者 | 开发者正在积极写代码、处理该任务。 | 开发者认领并开发时手动移入。 |
| **🔵 Waiting for PO Approval** | 产品经理 (PO) | **【验收阶段】** 开发已完成，等待产品经理体验、走查和审批。 | 开发提 PR 或部署测试环境后移入。 |
| **✅ Done** | 所有人 | PO 验收通过，代码合并且达到上线标准。 | **PR 被 Merge 或验收通过时移入。** |
| **❌ Rejected** | PO / Tech Lead | 随时触发。需求不合理、重复提单、或因不可抗力被砍掉。 | 随时手动移入，并 Close 掉 Issue。 |

### 4.2 状态流转路线图 (State Machine)

*(注：`Rejected` 为全局终止状态，在进入 `Done` 之前的任何环节，若发现需求被砍，均可直接流转至 `Rejected` 并关闭议题。)*

```mermaid
stateDiagram-v2
    %% 定义样式
    classDef terminal fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef reject fill:#ffe6e6,stroke:#ff0000,stroke-width:2px;
    classDef done fill:#e6ffe6,stroke:#008000,stroke-width:2px;
    classDef review fill:#e6f2ff,stroke:#0066cc,stroke-width:2px;

    [*] --> BackLog : 新建 Issue

    BackLog --> Ready_For_Sprint : 需求评审通过/排期
    Ready_For_Sprint --> In_Progress : 研发接单开干
    
    In_Progress --> Waiting_for_PO_Approval : 研发完成，提交走查
    
    %% PO 验收的分支逻辑
    Waiting_for_PO_Approval --> In_Progress : ❌ 验收不通过，打回重做
    Waiting_for_PO_Approval --> Done : ✅ 验收通过，合并交付
    
    %% 随时可以被 Reject 的路径
    BackLog --> Rejected : 需求不合理/伪需求
    Ready_For_Sprint --> Rejected : 计划变更被砍
    In_Progress --> Rejected : 技术阻碍/终止开发
    Waiting_for_PO_Approval --> Rejected : 最终决定不做了

    Done --> [*]
    Rejected --> [*]

    class Done done
    class Rejected reject
    class Waiting_for_PO_Approval review
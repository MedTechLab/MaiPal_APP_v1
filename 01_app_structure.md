# 01_app_structure.md

## 1. 文档目的
本文件用于定义 MaiPal App 的整体信息架构与页面结构，用于指导 Flutter 项目的页面骨架、路由关系、主导航结构和模块划分。

本文件只回答以下问题：
- App 有哪些核心页面
- 页面如何分层
- 主导航如何组织
- 页面之间如何跳转
- 哪些内容属于同一页面，哪些内容属于独立页面

本文件不展开：
- 单页详细交互
- 组件级 UI 规则
- 复杂状态流转
- 后端接口字段细节

这些内容将分别放在后续文档中说明。

---

## 2. 产品结构定位
MaiPal 是一个基于中医辨证逻辑的 AI 健康陪伴 App。  
产品核心不是普通聊天，而是通过自然对话完成“望闻问切”式问诊体验，并在问诊结束后生成个性化健康报告、建议和调理计划。产品整体定位为非医疗、日常健康管理、情绪陪伴和长期健康记录。:contentReference[oaicite:4]{index=4}

---

## 3. App 一级结构
App 采用 3 个主 Tab 作为一级导航结构：

1. 对话
2. 总结 / 计划
3. 中医馆

这是当前产品的主信息架构，也是后续 Flutter 主框架的核心导航骨架。:contentReference[oaicite:5]{index=5}

---

## 4. 启动链路结构
用户首次进入 App 的启动链路如下：

1. SplashPage（启动页）
2. LoginPage（登录页）
3. BasicInfoPage（基础信息填写页）
4. PermissionPage（权限申请页）
5. MainTabPage（主应用页面）

### 4.1 登录与基础信息
登录后，用户进入基础信息填写页，填写最少必要信息：
- 用户名
- 性别
- 年龄

### 4.2 权限申请
首次进入统一申请：
- 摄像头权限
- 麦克风权限

权限页需要承接隐私说明和非医疗用途说明。原始文档已将摄像头、麦克风权限与“不作医疗用途”的提示放在首次进入流程中。:contentReference[oaicite:6]{index=6}

---

## 5. 主应用结构
用户完成启动链路后，进入 `MainTabPage`。  
`MainTabPage` 采用底部导航栏（Bottom Navigation Bar）承载 3 个主 Tab：

- ChatPage
- SummaryPlanPage
- TCMHallPage

默认进入 `ChatPage`。

---

## 6. Tab 1：对话页（ChatPage）

### 6.1 页面定位
这是产品的核心入口页面。  
用户在这里与“脉脉医生”进行自然对话，并完成 AI 问诊过程。

### 6.2 业务定位
“望闻问切”不作为前端固定步骤展示，而是隐藏在自然对话中，由后端 OpenClaw 根据上下文动态发起。原始文档明确要求不显示“望闻问切”结构，所有行为由脉脉自然发起。:contentReference[oaicite:7]{index=7}

### 6.3 页面归属
以下内容都属于 `ChatPage` 的范围：
- 脉脉人物形象展示
- 聊天消息区
- 文本输入
- 录音输入
- AI 问诊过程承接
- “望 / 闻 / 切”相关交互承接
- 问诊完成后的报告入口提示

### 6.4 页面关系
- `ChatPage` 是主应用默认入口页
- 问诊完成后，可进入 `SummaryPlanPage`
- `SummaryPlanPage` 中的“问脉脉”操作可返回 `ChatPage`

---

## 7. Tab 2：总结 / 计划页（SummaryPlanPage）

### 7.1 页面定位
这是问诊结果承接页，用于展示问诊后生成的健康结果、建议内容和调理计划。

### 7.2 页面结构定义
`SummaryPlanPage` 是一个整合页面，不拆分为多个独立详情页。  
页面内包含 3 个核心内容区块：

1. 检测报告
2. 建议报告
3. 健康计划

原始文档已明确第二个 Tab 包含这三大模块。:contentReference[oaicite:8]{index=8}

### 7.3 结构原则
在当前 MVP 中：
- 检测报告、建议报告、健康计划都在同一个页面内完成展示
- 页面以卡片区块方式组织内容
- 当前不拆分为 `ReportDetailPage`、`AdviceDetailPage`、`PlanDetailPage`

原始文档对 Tab2 的计划 UI 也采用了“顶部日历 + 下方多个卡片区块”的结构。:contentReference[oaicite:9]{index=9}

### 7.4 页面关系
- `ChatPage` 问诊完成后可进入 `SummaryPlanPage`
- 用户在 `SummaryPlanPage` 内查看报告、建议和计划
- 页面内支持“问脉脉”返回 `ChatPage`

---

## 8. Tab 3：中医馆页（TCMHallPage）

### 8.1 页面定位
这是服务展示入口页，用于承接药膳和看医生相关内容。

### 8.2 页面结构
`TCMHallPage` 顶部包含两个次级区域：
1. 药膳房
2. 看医生

这与原始文档中第三个 Tab 的定义一致。:contentReference[oaicite:10]{index=10}

### 8.3 相关页面
中医馆模块下包含以下页面：
- HerbFoodPage
- HerbFoodDetailPage
- DoctorBookingPage

### 8.4 MVP 边界
MVP 阶段中医馆只做展示，不做：
- 真实支付
- 真实下单
- 真实预约提交

原始文档已明确电商系统在 MVP 阶段仅做展示。:contentReference[oaicite:11]{index=11}

---

## 9. 页面清单

### 9.1 启动链路页面
1. SplashPage
2. LoginPage
3. BasicInfoPage
4. PermissionPage

### 9.2 主应用页面
5. MainTabPage
6. ChatPage
7. SummaryPlanPage
8. TCMHallPage

### 9.3 中医馆相关页面
9. HerbFoodPage
10. HerbFoodDetailPage
11. DoctorBookingPage

---

## 10. 页面跳转结构

### 10.1 启动链路
- SplashPage → LoginPage
- LoginPage → BasicInfoPage
- BasicInfoPage → PermissionPage
- PermissionPage → MainTabPage

### 10.2 主应用默认入口
- MainTabPage 默认进入 ChatPage

### 10.3 核心问诊链路
- ChatPage 问诊完成后 → SummaryPlanPage
- SummaryPlanPage 点击“问脉脉” → ChatPage

### 10.4 中医馆链路
- TCMHallPage → HerbFoodPage
- HerbFoodPage → HerbFoodDetailPage
- TCMHallPage → DoctorBookingPage
- HerbFoodDetailPage 可跳转回 ChatPage 继续问脉脉

---

## 11. MVP 页面优先级

### 第一优先级（必须先完成）
- LoginPage
- BasicInfoPage
- PermissionPage
- MainTabPage
- ChatPage
- SummaryPlanPage
- TCMHallPage

### 第二优先级（MVP 后续补齐）
- HerbFoodPage
- HerbFoodDetailPage
- DoctorBookingPage

---

## 12. 架构约束

### 12.1 前端职责
Flutter 前端负责：
- 页面展示
- 路由跳转
- 用户输入承接
- 摄像头 / 麦克风交互承接
- 报告与计划展示
- 本地用户数据管理

### 12.2 后端职责
OpenClaw 后端负责：
- 问诊逻辑
- 对话内容生成
- “望闻问切”触发判断
- 问诊完成判断
- 健康报告内容生成
- 建议内容生成

### 12.3 内容生成原则
- 对话内容不是前端写死的
- 健康报告内容不是前端写死的
- 前端只负责展示结构，内容由后端动态返回

---

## 13. 给 Copilot / Cursor 的开发要求
请先根据本文件完成 Flutter 项目的页面结构搭建和基础路由。

要求：
1. 使用 Flutter + Dart
2. 使用 BottomNavigationBar 搭建 3 个主 Tab
3. 先完成页面骨架和路由结构
4. `SummaryPlanPage` 按单页整合结构实现，不拆分多个详情页
5. 不要一开始写复杂业务逻辑
6. 先保证页面可运行、可跳转、结构清晰


# YSHOP 意象 AI-CRM

> Spring Boot 3 + LangChain4j + Vue3 前后端分离，打通企业微信 SCRM 一体，AI 智能助手 + MCP 可接入，帮销售全流程管好客户，从线索到成交、续费与库存全链路覆盖，直接拉动销售业绩。

**官网：** [https://www.yixiang.co/](https://www.yixiang.co/)  

---

## 产品简介

面向销售团队的 AI CRM：打通企业微信，与 SCRM 一体，覆盖线索、客户、商机到合同成交全流程。内置 AI 智能助手与 MCP 接入，可用自然语言办事，也可让 WorkBuddy / Cursor / Claude 等 Agent 直连本系统；进销存支持多仓调拨，合同支持续费提醒与支出核算，销售过程更可追踪。

**技术栈：** Spring Boot 3 · LangChain4j · MCP · Spring Security OAuth2 · MyBatis Plus · Redis · Vue3 · Element Plus · uni-app

---

## 项目价值

| | 能力 | 说明 |
|--|------|------|
| 1 | 前后端分离 | Spring Boot 3 + LangChain4j + Vue3，架构清晰、易扩展 |
| 2 | 企微 · SCRM | 打通企业微信，SCRM 一体，协作更顺畅 |
| 3 | 全流程管客户 | 从线索到成交、续费与支出全链路覆盖，过程可控 |
| 4 | AI 助手 + MCP | 自然语言办事，Agent 可经 MCP 按权限接入本系统 |

---

## 演示地址

| 入口 | 说明 |
|------|------|
| 产品介绍 | https://www.yixiang.co/p/yixiangcrmxitong.html |


---

## 功能特性

产品功能介绍。在客户、线索、商机、合同、项目、工作报告与 AI 助手基础上，新增 MCP 接入、合同续费/支出、多仓库存（调拨/正次转换）、绩效管理、企微部门绑定，以及财务、渠道活码、云呼叫、OCR 与在线收款等能力。

| 模块 | 功能 |
|------|------|
| AI 智能助手 | 查建日程/线索/客户/商机/合同，统计客户与本月业绩，查看员工销售简报，写日/周/月报 |
| MCP 接入 | 一键复制配置到 WorkBuddy / Cursor / Claude 等 Agent，按登录账号权限访问 CRM；支持站内 AI 绑定外部 MCP 服务 |
| 控制台 | 工作台、待办事项 |
| 日常办公 | 我的日程、审批管理、工作汇报、通知管理 |
| 线索管理 | 线索录入、分配、转移与转化，线索池、跟进记录 |
| 客户管理 | 客户全生命周期，团队协作、公海流转、标签、自定义表单 |
| 商机管理 | 商机需求、跟进与转化管理 |
| 合同管理 | 合同全流程；关注、异常标记、移交；续费到期提醒、续费类型与凭证；合同支出审批入账 |
| 发票管理 | 发票业务管理，支持关联回款 |
| 项目管理 | 项目分类、项目管理、任务管理 |
| 绩效管理 | 业绩目标、业绩分成与业绩统计独立模块 |
| 财务管理 | 发票管理、收支记账、账目科目、收支统计 |
| 多仓库存  | 多仓库主档、入库/出库/盘点、调拨、正次转换，仓 SKU 余额与流水可追溯 |
| 企微 / SCRM | 微信员工/客户、客群、群发、朋友圈、渠道活码、自动建群、素材、部门绑定 |
| 企业钉钉 | 钉钉配置、钉钉员工、钉钉客户 |
| 云呼中心 | Local 手机、SIP 浏览器 WebRTC、Gateway IP 话机三种模式 |
| AI OCR | 上传名片/证件等图片，自动识别客户信息并一键入库 |
| 合同收款 | 微信与支付宝在线收款（商业版） |
| 移动端 | uni-app 支持小程序与 H5 |
| 企业管理 | 员工管理、角色管理、部门管理、岗位管理 |

---



## 视频资料

如果对您有帮助，您可以点右上角 "Star" 支持一下，这样我们才有继续免费下去的动力，谢谢！QQ 交流群（入群前，请在网页右上角点 "Star"），群里有视频教程与开发文档哦！！

交流 QQ 群：544263002

---

## 项目说明

| 目录 | 说明 |
|------|------|
| `yshop-crm` | Java 后端工程 |
| `yshop-crm-vue` | 后台前端 Vue3 工程 |

---

## 本地快速启动

### 1. 环境要求

| 依赖 | 版本 |
|------|------|
| JDK | 17 |
| MySQL | 8 |
| Redis | 6+ |
| Node.js | 16+ |
| Maven | 3.8+ |

### 2. 开发工具

- IDEA（后端）
- VS Code（前端）

### 3. 后端启动

1. 使用 IDEA 打开 Java 工程，自动安装依赖  
2. 创建数据库，导入工程目录下 `sql/yshop-crm.sql`  
3. 修改 `yshop-server` 下 yml 中的数据库与 Redis 配置：

   ![配置示意](assets/3344.png)

4. 在工程目录执行：

   ```bash
   mvn clean install package '-Dmaven.test.skip=true'
   ```

5. 启动项目

### 4. 后台 Vue 启动

1. 用 VS Code 打开 Vue 工程，执行：

   ```bash
   pnpm install
   ```

2. 配置 API：

   ![API 配置](assets/3355.jpg)

3. 本地启动：

   ```bash
   npm run dev
   ```

---

## 后台截图

### CRM 系统效果图

| |
|:---:|
| ![CRM工作台](assets/screenshot-crm-workbench.png) |
| ![我的日程](assets/screenshot-crm-schedule.png) |
| ![CRM小助手](assets/screenshot-crm-assistant.png) |
| ![客户管理](assets/screenshot-customer.png) |
| ![合同审批](assets/screenshot-contract-approval.png) |

---

## 技术栈

**后端：** Spring Boot 3 · LangChain4j · MCP · Spring Security OAuth2 · MyBatis / MyBatis Plus · Redis · Lombok · Hutool

**前端：** Vue 3 · Element Plus · uni-app（Vue3）

---

## 特别鸣谢

- [ruoyi-vue-pro](https://gitee.com/zhijiantianya/ruoyi-vue-pro)
- [Element Plus](https://element-plus.gitee.io/zh-CN/)
- [Vue](https://cn.vuejs.org/)
- [pay-java-parent](https://gitee.com/egzosn/pay-java-parent)

---

## 开源协议

本项目采用比 Apache 2.0 更宽松的 [MIT License](https://gitee.com/guchengwuyue/crm/blob/master/LICENSE) 开源协议，个人与企业可 100% 免费使用，不用保留类作者、Copyright 信息。

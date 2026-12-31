# YSHOP 意象 AI-CRM

> Spring Boot 3 + LangChain4j+ Vue3 前后端分离，打通企业微信，多租户+SCRM一体，帮销售全流程管好客户，AI驱动精细化客户管理，从线索到成交全链路覆盖，直接拉动销售业绩。

**官网：** [https://www.yixiang.co/](https://www.yixiang.co/)

---

## 产品简介

YSHOP意象AI-CRM，面向销售团队的 AI CRM：打通企业微信，多租户与 SCRM 一体，覆盖线索、客户、商机到合同成交全流程。内置 AI 智能助手，用自然语言即可查询与创建日程、线索、客户、商机、合同，查看业绩并生成日/周/月报；同时支持库存管理与 AI OCR 识别客户，减少手工录入。

**技术栈：** Spring Boot 3 · LangChain4j  · Spring Security OAuth2 · MyBatis Plus · JWT · Redis · Vue3 · uni-app

---

## 演示地址

| 入口 | 说明 |
|------|------|
| 演示地址 | https://www.yixiang.co/p/yixiangcrmxitong.html|

---

## AI-CRM 功能列表

| 模块 | 功能 |
|------|------|
| 控制台 | 工作台、待办事项 |
| 日常办公 | 我的日程、审批管理、工作汇报、通知管理 |
| AI 助手 | CRM 小助手、模型配置 |
| 线索管理 | 线索管理、线索池、跟进记录 |
| 客户管理 | 客户管理、客户标签、系统配置（自定义表单） |
| 商机管理 | 商机需求、跟进记录 |
| 合同管理 | 合同订单、合同签约、合同回款、回款计划 |
| 项目管理 | 项目分类、项目管理、任务管理 |
| 财务管理 | 发票管理、收支记账、账目科目、收支统计 |
| 库存管理 | 商品管理、商品入库、商品出库、商品盘库、库存查询、入库时序、出库时序、供应商管理、支付配置 |
| 企微管理 | 微信员工、微信客户、客群列表、客户消息、客户群聊、朋友圈、渠道活码、自动建群、群发素材、微信配置 |
| 企业钉钉 | 钉钉配置、钉钉员工、钉钉客户 |
| 云呼中心 | 通话看板、云呼坐席、呼叫记录、云呼配置 |
| 企业管理 | 员工管理、角色管理、部门管理、岗位管理 |

---


## 视频资料
如果对您有帮助，您可以点右上角 "Star" 支持一下，这样我们才有继续免费下去的动力，谢谢！ QQ交流群 (入群前，请在网页右上角点 "Star" )，群里有视频教程与开发文档哦！！

交流QQ群：544263002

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


## 后台截图

### CRM系统效果图

| |
|:---:|
| ![CRM工作台](assets/screenshot-crm-workbench.png) |
| ![我的日程](assets/screenshot-crm-schedule.png) |
| ![CRM小助手](assets/screenshot-crm-assistant.png) |
| ![客户管理](assets/screenshot-customer.png) |
| ![合同审批](assets/screenshot-contract-approval.png) |


---

## 技术栈

**后端：** Spring Boot 3 · LangChain4j  ·  Spring Security OAuth2 · MyBatis / MyBatis Plus · Redis · Lombok · Hutool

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

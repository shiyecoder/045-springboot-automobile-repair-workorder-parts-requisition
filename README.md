# 汽车维修工单与配件领用管理系统

**项目编号** `045`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 045，汽车维修工单与配件领用管理系统」。具体材料以回复为准。

## 项目简介

面向中小型汽车维修门店，管理客户车辆、进厂预约、故障检测、维修报价、客户确认、技师派工、配件领退、质量检验、交车结算和返修记录。系统以维修业务闭环为重点，不接入车辆诊断硬件、保险定损和在线支付。

#### 适用角色

- **车主客户**　维护车辆、提交预约、查看报价与维修进度、确认维修项目和评价。
- **服务顾问**　接车建单、登记检测结果、制定报价、跟进确认和交车。
- **维修技师**　领取任务、记录工时、维修过程、检测数据和完工情况。
- **质检/门店经理**　检验车辆、审批异常、查看运营统计和系统配置。

#### 核心功能

按车牌、手机号、车架号查询历史维修、配件更换和返修情况。

**预约与接车管理**

客户或服务顾问创建保养、维修、检测预约，选择期望时间和问题类型。接车时记录当前里程、油量、外观划痕、随车物品和现场图片。系统生成唯一维修工单号，并记录预计完工时间和服务顾问。

**检测与维修项目管理**

技师按检查清单登记检测项、结果、故障描述、严重程度和建议。服务顾问从标准项目库选择工时项目，也可添加经审批的临时项目。将检测结果分为建议维修、建议观察和正常，并形成客户可见报告。

客户可逐项同意或拒绝，服务顾问记录确认方式和确认时间。

**派工与维修进度**

根据工种、技能和在制任务分配技师，支持一单多项目分别派工。技师记录开始、暂停、继续、完成时间及实际工时和维修说明。

记录批次、数量、领用工单、技师和旧件处理方式，库存不足时预警。

**质量检验与返工**

质检人员按项目和安全检查清单记录合格、不合格及说明。不合格项目退回原技师返工，保留返工次数、原因和复检记录。全部项目合格后工单才能进入待交车状态。

**交车与线下结算**

登记现金、微信、支付宝等线下收款、退款和欠款，不接入支付接口。交车时记录车辆里程、客户验收、旧件领取和交车凭证。

**质保与返修管理**

为维修项目配置质保天数或里程，自动计算质保期限。车主可发起返修，关联原工单、原项目并记录问题和责任判定。返修完成后单独质检和评价，统计返修率与常见原因。

提供员工、用户、角色、菜单、字典、项目库、公告、日志和参数管理。

首页展示今日进厂、在修车辆、待确认报价、待质检、库存预警和当月产值。

#### 业务流程与规则

**关键业务流程与规则**

预约 → 接车建单 → 检测 → 报价 → 客户确认 → 派工维修 → 配件领用 → 质检 → 结算交车。未经客户确认的收费项目不得进入正式派工和配件领用流程。未通过质检或存在未结费用的工单不能直接完成交车。

- **主流程**　接车登记→故障诊断→报价确认→维修领料→质量检验→交车结算。

#### 系统设计

**技术与运行要求**

前后端分离，统一响应、分页、异常、参数校验、时间格式与权限处理。车辆、故障、配件和交车凭证均使用图片上传组件。所有列表分页，角色动态菜单，工单关键状态变化必须记录日志。

#### 可演示的业务场景

**验收范围**

完成客户车辆、预约接车、检测报价、确认派工、配件领退、质检交车、质保返修和统计闭环。测试数据覆盖保养、一般维修、多次报价、库存不足、质检返工和质保返修。不要求车辆诊断仪接入、保险公司接口、在线支付和复杂财务总账。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/045/10.jpg)

### 功能要点

- 客户与车辆档案

- 预约与接车管理

- 检测与维修项目管理

- 报价与客户确认

- 派工与维修进度

- 配件库存与领退

- 质量检验与返工

- 交车与线下结算

### 演示视频

原项目包含演示视频。联系时发送「领取项目 045」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

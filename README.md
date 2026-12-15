# 基于SpringBoot+Vue的露营营地预订与装备租赁系统

**项目编号** `NEW-037`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-037，基于SpringBoot+Vue的露营营地预订与装备租赁系统」。具体材料以回复为准。

## 项目简介

营位与装备统一库存管理，按日期分时段预订，套餐组合销售，结合天气预警支持无损改期，装备押金与损坏赔偿线上化。

露营火了之后，营地周末爆满、工作日空置，营位和装备分开订容易冲突。天气突变导致退改频繁，规则不清就容易吵架。

#### 适用角色

- **露营者**　选营位、订装备、查看天气、改期退订。
- **营地管理员**　营位与装备维护、价格日历、订单处理。
- **装备管理员**　装备出入库、检查、维修。

#### 核心功能

**营位与价格**

- **价格日历**　周末与节假日溢价。
- **临时关闭**　维护或天气原因关闭单个营位。

**预订与装备**

- **日期选择**　按日历选入住与退营。
- **装备加购**　按库存可选，自动算租金与押金。

**天气与退改**

- **天气预警**　出行前 48 小时推送。
- **无损改期**　橙色预警以上可免费改期。
- **退订规则**　入住前 3 天可退，之后扣 30%。

#### 业务流程与规则

**核心业务流程**

营地维护营位（类型、容量、设施）与装备清单。用户选日期与营位，加购装备套餐，支付定金。出行前推送天气预警，恶劣天气可无损改期。到营签到，领取装备并检查，押金冻结。退营归还装备，检查无损后退押金。

**关键业务规则**

同一营位同一日期不可重复预订。橙色及以上天气预警，入住前 48 小时可无损改期。装备损坏按押金比例扣除，最高扣满押金。未归还装备的订单不可标记完成。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **营位**　相关记录包括营位编号、类型、容纳人数、设施、基础价、可用、维护中。
- **价格日历**　相关记录包括营位、日期、价格、是否可订。
- **装备**　相关记录包括装备名、类别、押金、日租金、库存、良好、需维修、报废。
- **预订单**　相关记录包括预订号、用户、营位、入住、退营、订单金额、押金。
- **装备明细**　相关记录包括预订、装备、数量、租用天数、是否已归还、损坏赔偿。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用营位、价格日历、装备定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-037/10.jpg)

### 功能要点

- 营位与价格

- 预订与装备

- 天气与退改

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-037」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

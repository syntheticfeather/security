使用TAM2.1.2对人力资源管理系统进行威胁建模我们将构建一个人力资源管理的系统。 该系统具有以下功能：1）在局域网和封闭环境中运行。
2）仅供该企业内部使用。
3）管理员的维护功能。
4）HR人员的员工管理功能。
5）HR财务人员的工资管理功能。
6）保安人员的访客管理功能。
7）HR人员的休假管理。
8）HR部门管理者的业务概览功能。
9）其他你们觉得合理的人力资源管理系统包含的功能

完成以下要求：
1）关于用户的描述。
2）关于架构的描述。
3）UML用例图。
4）关于安全要求的描述。
5）数据流图。
6）威胁建模。
7）威胁分析报告。



### 1. Threat Model
- **Business Objectives**
  - Human Resource Management System
- **Application Decomposition**
  - Roles
    - User Roles
      - Admin
    - Service Roles
  - Data
  - Components
  - External Dependencies
- **Application Use Cases**
- **Threats**
  - Confidentiality
  - Integrity
  - Availability
- **Attack Library**
  - Attacks
  - Relevancies

TAM使用版本为 v2.1.2


@startuml
title HRMS 完整业务用例图

left to right direction
skinparam packageStyle rectangle

' 抽象角色与具体角色定义
actor "员工" as Employee
actor "HR专员" as HR_Specialist
actor "HR财务" as HR_Finance
actor "保安" as Security_Guard
actor "HR经理" as HR_Manager
actor "系统管理员" as Admin
actor "招聘专员" as Recruiter

HR_Finance --|> HR_Specialist
HR_Manager --|> HR_Specialist
Recruiter --|> HR_Specialist

package "人力资源管理系统 (HRMS)" {
    ' 核心用例
    usecase "用户认证" as UC01
    usecase "员工信息管理" as UC02
    usecase "工资计算与发放" as UC03
    usecase "访客登记与查询" as UC04
    usecase "请假申请与审批" as UC05
    usecase "系统配置与维护" as UC06
    usecase "业务总览仪表盘" as UC07
    usecase "审计日志查看" as UC08
    usecase "修改密码" as UC09
    usecase "招聘管理" as UC10

    ' 扩展用例
    usecase "二次审批" as Ext1
    usecase "数据备份" as Ext2
    usecase "日志存档" as Ext3
    usecase "入职办理" as Ext4
    usecase "离职办理" as Ext5
    usecase "邮件通知" as Ext6
    usecase "发布职位" as Ext7
    usecase "安排面试" as Ext8
}

' 基础关联
Employee --> UC05
Employee --> UC09
Employee --> UC02
HR_Specialist --> UC02
HR_Specialist --> UC05
HR_Finance --> UC03
Security_Guard --> UC04
HR_Manager --> UC07
HR_Manager --> UC02
HR_Manager --> UC03
Admin --> UC06
Admin --> UC08
Admin --> UC09
Recruiter --> UC10

' 扩展关系（扩展用例指向基本用例，PlantUML 用 .>）
Ext1 .> UC03 : <<extend>>
Ext2 .> UC06 : <<extend>>
Ext3 .> UC06 : <<extend>>
Ext4 .> UC02 : <<extend>>
Ext5 .> UC02 : <<extend>>
Ext6 .> UC05 : <<extend>>
Ext7 .> UC10 : <<extend>>
Ext8 .> UC10 : <<extend>>
@enduml


```mermaid
graph TD
    %% 外部实体（用户角色）
    employee[员工]
    hr_specialist[HR专员]
    hr_finance[HR财务]
    security_guard[保安]
    hr_manager[HR经理]
    admin[系统管理员]
    recruiter[招聘专员]

    %% 外部系统
    ad[(活动目录 AD)]
    email[(邮件服务)]
    file[(文件存储)]

    %% 边界 1：用户工作站（低信任）
    subgraph Workstation [【信任边界 1】 用户工作站 - 低信任区]
        client[桌面客户端]
    end

    %% 边界 2：服务器区域（高信任）
    subgraph ServerZone [【信任边界 2】 核心服务器 - 高信任区]
        auth[身份验证服务]
        logic[HR业务逻辑处理]
        payroll[工资计算引擎]
        db[(核心数据库)]
    end

    %% 角色到客户端
    employee --> client
    hr_specialist --> client
    hr_finance --> client
    security_guard --> client
    hr_manager --> client
    admin --> client
    recruiter --> client

    %% ===== 跨信任边界通信 =====
    client -- "跨边界: 身份凭证" --> auth
    client -- "跨边界: HR数据请求" --> logic
    client -- "跨边界: 简历上传/下载" --> file

    %% ===== 核心服务器内部交互 =====
    auth -- "跨边界: 验证身份(LDAP)" --> ad
    auth -- "内部: 派发会话令牌" --> logic
    
    logic -- "内部: SQL读写业务数据" --> db
    logic -- "跨边界: 触发审批邮件" --> email
    
    payroll -- "内部: 读写工资表" --> db

    %% ===== 审计日志自动写入 =====
    logic -. "内部: 写入操作审计日志" .-> db
    auth -. "内部: 写入登录日志" .-> db

    %% 图例与节点颜色样式
    classDef ext fill:#f9f,stroke:#333,stroke-width:2px;
    classDef proc fill:#bbf,stroke:#333,stroke-width:1px;
    classDef db fill:#9bf,stroke:#333,stroke-width:1px;
    
    class employee,hr_specialist,hr_finance,security_guard,hr_manager,admin,recruiter ext;
    class client,auth,logic,payroll proc;
    class db,ad,email,file db;
```
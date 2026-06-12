# HRMS 架构描述文档

## 1. 系统概述

人力资源管理系统（HRMS）是一个基于 **C/S 三层架构** 的桌面应用程序，运行于企业内部局域网，不接入互联网。系统为 HR 专员、HR 财务、保安、HR 管理者、招聘专员及普通员工提供角色化的桌面客户端，通过中心化应用服务器访问统一数据库。

---

## 2. 架构选型

| 决策项 | 选择 | 理由 |
|--------|------|------|
| **架构模式** | C/S 三层架构（Client-Server） | 局域网环境；客户端需要复杂交互（表格、表单、报表）；不需要浏览器兼容 |
| **客户端** | Windows 桌面客户端（.NET） | 企业统一 Windows 环境；安装部署可控 |
| **通信协议** | TCP/IP（局域网内） | 封闭网络，无互联网暴露面 |
| **数据库** | SQL Server | 与 .NET 技术栈原生集成；企业已有 SQL Server 许可 |

---

## 3. 系统组件

### 3.1 组件总览

```
┌─────────────────────────────────────────────────────────────────┐
│                       CORPORATE LAN                              │
│                                                                  │
│  ┌──────────────────┐   ┌──────────────────┐   ┌──────────────┐ │
│  │  Desktop Client   │   │  Desktop Client   │   │  Desktop     │ │
│  │  (HR Specialist)  │   │  (HR Finance)     │   │  Client ...  │ │
│  └────────┬─────────┘   └────────┬─────────┘   └──────┬───────┘ │
│           │                      │                     │         │
│           └──────────────────────┼─────────────────────┘         │
│                                  │ TCP/IP                        │
│                    ┌─────────────┴─────────────┐                 │
│                    │   Trust Boundary ①        │                 │
│                    └─────────────┬─────────────┘                 │
│                                  ▼                               │
│           ┌──────────────────────────────────────────┐          │
│           │         Application Server               │          │
│           │  ┌────────────────────┐                  │          │
│           │  │ Authentication     │                  │          │
│           │  │ Service            │                  │          │
│           │  └────────────────────┘                  │          │
│           │  ┌────────────────────┐                  │          │
│           │  │ Payroll Engine     │                  │          │
│           │  └────────────────────┘                  │          │
│           └──────────────────────┬───────────────────┘          │
│                                  │ SQL / ODBC                    │
│                    ┌─────────────┴─────────────┐                 │
│                    │   Trust Boundary ②        │                 │
│                    └─────────────┬─────────────┘                 │
│                                  ▼                               │
│           ┌──────────────────────────────────────────┐          │
│           │           Database Server                 │          │
│           │           (SQL Server)                    │          │
│           └──────────────────────────────────────────┘          │
│                                                                  │
│  ┌────────────────┐  ┌───────────────┐  ┌──────────────────┐   │
│  │ Active         │  │ Email         │  │ File Storage     │   │
│  │ Directory      │  │ Service       │  │ Server           │   │
│  └────────────────┘  └───────────────┘  └──────────────────┘   │
│       外部依赖             外部依赖             外部依赖           │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 组件详细说明

#### 3.2.1 Desktop Client（桌面客户端）

| 属性 | 值 |
|------|-----|
| **Service Type** | Thick Client |
| **Technology** | .NET（Windows Forms / WPF） |
| **Run As** | 登录用户身份 |
| **功能** | 为各角色提供差异化 UI，处理用户输入，展示数据。不存储数据，所有数据通过 Application Server 获取和提交。 |
| **通信** | 通过 TCP/IP 与 Application Server 通信 |
| **访问角色** | System Administrator, HR Specialist, HR Finance, Security Guard, HR Manager, Employee, Recruiter |

#### 3.2.2 Application Server（应用服务器）

| 属性 | 值 |
|------|-----|
| **Service Type** | Windows Service |
| **Technology** | .NET |
| **Run As** | AppServerIdentity |
| **功能** | 核心业务逻辑层：员工管理、薪资计算、休假处理、访客追踪、招聘流程。承载 Authentication Service 和 Payroll Engine 两个子组件。作为 Windows Service 常驻运行。 |
| **处理数据** | 全部 9 类数据实体 |
| **子组件** | Authentication Service, Payroll Engine |

#### 3.2.3 Authentication Service（认证服务，子组件）

| 属性 | 值 |
|------|-----|
| **Service Type** | Windows Service |
| **Technology** | .NET |
| **Run As** | AuthServiceIdentity |
| **功能** | 用户登录认证、凭据验证、会话令牌生成、基于角色的访问控制。可集成企业 AD 实现 SSO。 |
| **处理数据** | UserAccount |

#### 3.2.4 Payroll Engine（薪资引擎，子组件）

| 属性 | 值 |
|------|-----|
| **Service Type** | Windows Service |
| **Technology** | .NET |
| **Run As** | AppServerIdentity |
| **功能** | 核心薪资计算模块：根据基本工资、奖金、扣款计算实发工资。仅在指定薪资周期内运行。发放前需双人审批。 |
| **处理数据** | Payroll, Employee |

#### 3.2.5 Database Server（数据库服务器）

| 属性 | 值 |
|------|-----|
| **Service Type** | Database |
| **Technology** | SQL Server |
| **Run As** | DBServerIdentity |
| **功能** | 集中式关系数据库，存储全部 HR 数据。仅允许 Application Server 访问，拒绝客户端直连。部署于独立服务器。 |
| **处理数据** | Employee, UserAccount, Payroll, LeaveRecord, Visitor, AuditLog, Department, JobPosting, Candidate |

---

## 4. 外部依赖

| 依赖 | Dependency Type | 说明 | 信任级别 |
|------|:--:|------|:--:|
| **Corporate Active Directory** | Windows Service | 企业目录服务（LDAP/Kerberos），用于用户身份管理和可选 SSO 集成。运行于域控制器。 | Trusted |
| **Email Notification Service** | Windows Service | 内部 SMTP 服务器，用于发送休假审批通知、面试邀请和系统告警。 | Trusted |
| **File Storage Server** | File Service | 网络共享存储（SMB/CIFS），用于存储候选人简历、员工文档和生成报表。 | Trusted |

---

## 5. 数据实体

| 数据实体 | Data Classification | 说明 |
|---------|:--:|------|
| **Employee** | High Business Impact PII | 员工个人信息与在职记录 |
| **UserAccount** | High Business Impact PII | 系统登录凭据与角色分配 |
| **Payroll** | High Business Impact PII | 薪资计算与发放记录 |
| **Candidate** | High Business Impact PII | 候选人个人信息与招聘进度 |
| **LeaveRecord** | Medium Business Impact PII | 休假申请与审批记录 |
| **Visitor** | Medium Business Impact PII | 访客登记与出入记录 |
| **AuditLog** | Medium Business Impact | 全系统操作审计轨迹 |
| **Department** | Low Business Impact | 组织部门结构 |
| **JobPosting** | Low Business Impact | 招聘职位发布 |

---

## 6. 服务角色（Service Roles）

系统中的服务角色（即进程运行时的身份标识）：

| Service Role | 关联组件 | 职责 |
|-------------|---------|------|
| **AppServerIdentity** | Application Server, Payroll Engine | 应用服务器进程账户，代表用户访问数据库 |
| **AuthServiceIdentity** | Authentication Service | 认证服务运行身份，处理凭据验证和会话管理 |
| **DBServerIdentity** | Database Server | 数据库服务运行身份，执行数据存储和检索 |

---

## 7. 信任边界

```
Trust Boundary ①：Desktop Client ←→ Application Server
  - 数据在 LAN 内 TCP/IP 传输
  - 客户端不可信（用户操作不可控）
  - 需认证 + 会话管理 + 传输加密

Trust Boundary ②：Application Server ←→ Database Server
  - SQL/ODBC 连接
  - 仅 AppServerIdentity 有 DB 访问权限
  - 需连接加密 + IP 白名单
```

| 信任边界 | 跨越方 | 安全控制 |
|---------|-------|---------|
| TB-01 | Desktop Client → App Server | 用户认证、会话 Token、传输加密（TLS） |
| TB-02 | App Server → Database Server | 服务账户认证、连接加密、IP 限制 |

---

## 8. 技术栈总览

| 层级 | 技术 | 说明 |
|------|------|------|
| 客户端 | .NET (WPF / Windows Forms) | Windows 桌面客户端 |
| 应用服务器 | .NET (Windows Service) | 业务逻辑 + 认证 + 薪资引擎 |
| 数据库 | SQL Server | 关系型数据库 |
| 认证 | Forms Authentication + AD 集成 | 本地账户 + 域账户可选 |
| 通信 | TCP/IP | 局域网内部通信 |
| 外部集成 | AD, SMTP, SMB/CIFS | 企业基础设施 |

---

## 9. 部署拓扑

```
┌─────────────────────────────────────────────────┐
│                企业局域网 192.168.x.x              │
│                                                  │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│   │ 工作站 1  │  │ 工作站 2  │  │ 工作站 N  │      │
│   │Desktop   │  │Desktop   │  │Desktop   │      │
│   │Client    │  │Client    │  │Client    │      │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘      │
│        │             │             │             │
│        └──────────┬──┴─────────────┘             │
│                   │                              │
│          ┌────────┴────────┐                     │
│          │ App Server      │                     │
│          │ (Win Service)   │                     │
│          │ IP: 192.168.1.10│                    │
│          └────────┬────────┘                     │
│                   │                              │
│          ┌────────┴────────┐                     │
│          │ DB Server       │                     │
│          │ (SQL Server)    │                     │
│          │ IP: 192.168.1.20│                    │
│          └─────────────────┘                     │
│                                                  │
│   外部（同一局域网内）：                           │
│   ┌────────┐ ┌────────┐ ┌────────┐              │
│   │AD 域控  │ │SMTP   │ │文件存储 │              │
│   └────────┘ └────────┘ └────────┘              │
└─────────────────────────────────────────────────┘
```

# Phase 1：TAM 2.1.2 录入指南

> **对照 TAM 导航树，从上到下逐项填写。** 左侧是 TAM 树节点，右侧是你要填的内容。

---

## 1. Business Objectives（业务目标）

> TAM 路径：`Threat Model → Business Objectives`
> 操作：右键 → Add Business Objective，填 ≤5 条

| # | Objective Name | Description |
|---|---------------|-------------|
| 1 | **Employee Data Confidentiality** | Protect employee personal information (name, ID, contact, salary) from unauthorized access. Only authorized roles can read/write data within their permitted scope. |
| 2 | **Payroll Integrity** | Ensure salary calculation and disbursement data cannot be tampered with. All payroll modifications must be traceable to an authorized HR Finance user. |
| 3 | **System Availability** | The HRMS must be available during business hours (8:00–18:00) on the corporate LAN. Downtime must not exceed 1 hour per incident. |
| 4 | **Role-Based Access Control** | Enforce strict separation of duties. Each user role has explicitly defined CRUD permissions. No user can perform operations outside their role boundary. |
| 5 | **Auditability** | All sensitive operations (payroll changes, employee record modifications, visitor check-in/out, leave approvals) must be logged with timestamp, user identity, and action details. |

---

## 2. Application Decomposition

> TAM 路径：`Threat Model → Application Decomposition`

---

### 2.1 Roles — User Roles

> TAM 路径：`Application Decomposition → Roles → User Roles`
> 操作：右键 → Add User Role

| # | Role Name | Description | Authentication Mechanism | Approx. Identities | Trust Level |
|---|-----------|-------------|-------------------------|-------------------|-------------|
| 1 | **System Administrator** | Manages system configuration, user accounts, access control, and audit logs. Full administrative access. | Windows Authentication | 1-10 | High |
| 2 | **HR Specialist** | Handles day-to-day employee records (onboarding, updates, offboarding) and processes leave approvals. | Windows Authentication | 10-100 | Medium |
| 3 | **HR Finance** | Responsible for payroll calculation, salary disbursement, and compensation reporting. | Forms Authentication | 1-10 | Medium-High |
| 4 | **Security Guard** | Registers visitors, queries visitor history, manages visitor badge/log records. | Windows Authentication | 10-100 | Low |
| 5 | **HR Manager** | Views business overview dashboards and cross-module reports. Read-only access across all functions. | Windows Authentication | 1-10 | Medium-High |
| 6 | **Employee** | Regular employee: views own information, applies for leave, changes own password. | Windows Authentication | 100-1000 | Low |
| 7 | **Recruiter** | Manages recruitment lifecycle: posts jobs, screens candidates, schedules interviews, processes hiring. | Windows Authentication | 1-10 | Medium |

---

### 2.2 Roles — Service Roles

> TAM 路径：`Application Decomposition → Roles → Service Roles`
> 操作：右键 → Add Service Role

| # | Service Role Name | Description | Authentication Mechanism | Approx. Identities | Associated Component |
|---|-------------------|-------------|-------------------------|-------------------|----------------------|
| 1 | **AppServerIdentity** | Runtime identity under which the Application Server process executes. Accesses the database on behalf of users. | Windows Authentication | 1 | Application Server |
| 2 | **DBServerIdentity** | Runtime identity for the Database Server service. Performs data storage and retrieval operations. | Windows Authentication | 1 | Database Server |
| 3 | **AuthServiceIdentity** | Runtime identity for the Authentication Service. Validates user credentials and manages sessions. | Windows Authentication | 1 | Authentication Service |

---

### 2.3 Data

> TAM 路径：`Application Decomposition → Data`
> 操作：右键 → Add Data
> 每个 Data 有三个标签页：**Description** → **Data Classification** → **Access Control**

#### 2.3.1 Data 1：Employee

| 字段 | 值 |
|------|-----|
| **Name** | Employee |
| **Description** | Employee personal and employment records |
| **Data Elements** | Name, IDNumber, ContactInfo, Department, Position, HireDate, Status |
| **Data Classification** | High Business Impact PII |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☑ | ☑ | ☑ | ☑ | — |
| HR Specialist | ☑ | ☑ | ☑ | ☐ | — |
| HR Finance | ☐ | ☑ | ☐ | ☐ | — |
| Security Guard | ☐ | ☑ | ☐ | ☐ | HostEmployeeID = self only |
| HR Manager | ☐ | ☑ | ☐ | ☐ | — |
| Employee | ☐ | ☑ | ☐ | ☐ | EmployeeID = self only |
| Recruiter | ☐ | ☐ | ☐ | ☐ | — |

---

#### 2.3.2 Data 2：UserAccount

| 字段 | 值 |
|------|-----|
| **Name** | UserAccount |
| **Description** | System login credentials, password hashes, and role assignments |
| **Data Elements** | Username, PasswordHash, Role, EmployeeID (FK), LastLoginTime |
| **Data Classification** | High Business Impact PII |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☑ | ☑ | ☑ | ☑ | — |
| HR Specialist | ☐ | ☐ | ☐ | ☐ | — |
| HR Finance | ☐ | ☐ | ☐ | ☐ | — |
| Security Guard | ☐ | ☐ | ☐ | ☐ | — |
| HR Manager | ☐ | ☐ | ☐ | ☐ | — |
| Employee | ☐ | ☑ | ☑ | ☐ | EmployeeID = self only (password change only) |
| Recruiter | ☐ | ☐ | ☐ | ☐ | — |

---

#### 2.3.3 Data 3：Payroll

| 字段 | 值 |
|------|-----|
| **Name** | Payroll |
| **Description** | Salary calculation results and compensation records |
| **Data Elements** | EmployeeID (FK), BaseSalary, Bonus, Deduction, NetPay, PayMonth, ModifiedBy, ModifiedTime |
| **Data Classification** | High Business Impact PII |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☐ | ☐ | ☐ | ☐ | — |
| HR Specialist | ☐ | ☐ | ☐ | ☐ | — |
| HR Finance | ☑ | ☑ | ☑ | ☐ | — |
| Security Guard | ☐ | ☐ | ☐ | ☐ | — |
| HR Manager | ☐ | ☑ | ☐ | ☐ | Aggregated/department-level only |
| Employee | ☐ | ☑ | ☐ | ☐ | EmployeeID = self only |
| Recruiter | ☐ | ☐ | ☐ | ☐ | — |

---

#### 2.3.4 Data 4：LeaveRecord

| 字段 | 值 |
|------|-----|
| **Name** | LeaveRecord |
| **Description** | Leave applications, approval status, and processing history |
| **Data Elements** | EmployeeID (FK), LeaveType, StartDate, EndDate, Reason, Status, ApproverID (FK), ApprovedTime |
| **Data Classification** | Medium Business Impact PII |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☐ | ☐ | ☐ | ☐ | — |
| HR Specialist | ☐ | ☑ | ☑ | ☐ | Update only Status field for approval |
| HR Finance | ☐ | ☐ | ☐ | ☐ | — |
| Security Guard | ☐ | ☐ | ☐ | ☐ | — |
| HR Manager | ☐ | ☑ | ☐ | ☐ | — |
| Employee | ☑ | ☑ | ☐ | ☐ | EmployeeID = self only |
| Recruiter | ☐ | ☐ | ☐ | ☐ | — |

---

#### 2.3.5 Data 5：Visitor

| 字段 | 值 |
|------|-----|
| **Name** | Visitor |
| **Description** | Visitor registration, check-in/out logs, and badge assignment |
| **Data Elements** | VisitorName, IDNumber, HostEmployeeID (FK), Purpose, CheckInTime, CheckOutTime, BadgeNumber |
| **Data Classification** | Medium Business Impact PII |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☐ | ☐ | ☐ | ☐ | — |
| HR Specialist | ☐ | ☐ | ☐ | ☐ | — |
| HR Finance | ☐ | ☐ | ☐ | ☐ | — |
| Security Guard | ☑ | ☑ | ☑ | ☐ | — |
| HR Manager | ☐ | ☑ | ☐ | ☐ | — |
| Employee | ☐ | ☐ | ☐ | ☐ | — |
| Recruiter | ☐ | ☐ | ☐ | ☐ | — |

---

#### 2.3.6 Data 6：AuditLog

| 字段 | 值 |
|------|-----|
| **Name** | AuditLog |
| **Description** | System-wide operation audit trail for all sensitive actions |
| **Data Elements** | Timestamp, UserID (FK), Action, TargetObject, TargetID, OldValue, NewValue, IPAddress |
| **Data Classification** | Medium Business Impact |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☑ | ☑ | ☐ | ☐ | Auto-created by system; manual Read only |
| HR Specialist | ☐ | ☐ | ☐ | ☐ | — |
| HR Finance | ☐ | ☐ | ☐ | ☐ | — |
| Security Guard | ☐ | ☐ | ☐ | ☐ | — |
| HR Manager | ☐ | ☐ | ☐ | ☐ | — |
| Employee | ☐ | ☐ | ☐ | ☐ | — |
| Recruiter | ☐ | ☐ | ☐ | ☐ | — |

---

#### 2.3.7 Data 7：Department

| 字段 | 值 |
|------|-----|
| **Name** | Department |
| **Description** | Organizational department hierarchy and structure |
| **Data Elements** | DeptName, DeptCode, ManagerID (FK), ParentDeptID (FK) |
| **Data Classification** | Low Business Impact |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☑ | ☑ | ☑ | ☑ | — |
| HR Specialist | ☐ | ☑ | ☐ | ☐ | — |
| HR Finance | ☐ | ☑ | ☐ | ☐ | — |
| Security Guard | ☐ | ☐ | ☐ | ☐ | — |
| HR Manager | ☐ | ☑ | ☐ | ☐ | — |
| Employee | ☐ | ☑ | ☐ | ☐ | — |
| Recruiter | ☐ | ☑ | ☐ | ☐ | — |

---

#### 2.3.8 Data 8：JobPosting

| 字段 | 值 |
|------|-----|
| **Name** | JobPosting |
| **Description** | Recruitment job advertisements with requirements and deadlines |
| **Data Elements** | JobTitle, Department, Description, Requirements, PostDate, Deadline, Status |
| **Data Classification** | Low Business Impact |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☐ | ☐ | ☐ | ☐ | — |
| HR Specialist | ☐ | ☐ | ☐ | ☐ | — |
| HR Finance | ☐ | ☐ | ☐ | ☐ | — |
| Security Guard | ☐ | ☐ | ☐ | ☐ | — |
| HR Manager | ☐ | ☑ | ☐ | ☐ | — |
| Employee | ☐ | ☑ | ☐ | ☐ | — |
| Recruiter | ☑ | ☑ | ☑ | ☑ | — |

---

#### 2.3.9 Data 9：Candidate

| 字段 | 值 |
|------|-----|
| **Name** | Candidate |
| **Description** | Job applicant personal information, resume, and hiring progress |
| **Data Elements** | Name, ContactInfo, ResumePath, AppliedJobID (FK), Education, Experience, InterviewStatus, HiringStatus |
| **Data Classification** | High Business Impact PII |

**Access Control：**

| Role | Create | Read | Update | Delete | Condition |
|------|:---:|:---:|:---:|:---:|------|
| System Administrator | ☐ | ☐ | ☐ | ☐ | — |
| HR Specialist | ☐ | ☐ | ☐ | ☐ | — |
| HR Finance | ☐ | ☐ | ☐ | ☐ | — |
| Security Guard | ☐ | ☐ | ☐ | ☐ | — |
| HR Manager | ☐ | ☑ | ☐ | ☐ | — |
| Employee | ☐ | ☐ | ☐ | ☐ | — |
| Recruiter | ☑ | ☑ | ☑ | ☐ | — |

---

### 2.4 Data Classification 速查

> TAM 下拉框选项及本文档中各 Data 的对照

| Data Classification | 含义 | 适用的 Data |
|---------------------|------|------------|
| **High Business Impact PII** | 高敏感个人身份信息 | Employee, UserAccount, Payroll, Candidate |
| **Medium Business Impact PII** | 中敏感个人身份信息 | LeaveRecord, Visitor |
| **Medium Business Impact** | 中业务影响（非 PII） | AuditLog |
| **Low Business Impact** | 低业务影响（非 PII） | Department, JobPosting |

---

### 2.5 Components

> TAM 路径：`Application Decomposition → Components`
> 操作：右键 → Add Component，支持二层嵌套（Component → Sub-component）
> 每个 Component 有 8 个字段：Name / Description / Service Type / Technology / Run As / Roles / Data / Relevancies

---

#### 2.5.1 Component 1：Desktop Client

| 字段 | 值 |
|------|-----|
| **Name** | Desktop Client |
| **Description** | Windows desktop application installed on each user's workstation. Provides role-specific UI. Communicates with Application Server via TCP/IP within the corporate LAN. Does NOT store data locally — all data is fetched from and sent to the Application Server. |
| **Service Type** | Thick Client |
| **Technology** | .NET |
| **Run As** | *(logged-in user identity)* |
| **Roles** | System Administrator, HR Specialist, HR Finance, Security Guard, HR Manager, Employee, Recruiter |
| **Data** | *(none stored locally; displays data from Application Server)* |
| **Relevancies** | *(勾选)* ☑ utilizes a network protocol, ☑ utilizes Forms Authentication |

---

#### 2.5.2 Component 2：Application Server

| 字段 | 值 |
|------|-----|
| **Name** | Application Server |
| **Description** | Central business logic server handling all HR operations: employee management, payroll calculation, leave processing, visitor tracking, recruitment workflows. Hosts Authentication Service and Payroll Engine as sub-components. Runs as a Windows Service. |
| **Service Type** | Windows Service |
| **Technology** | .NET |
| **Run As** | AppServerIdentity |
| **Roles** | AppServerIdentity |
| **Data** | Employee, UserAccount, Payroll, LeaveRecord, Visitor, AuditLog, Department, JobPosting, Candidate |
| **Relevancies** | *(勾选)* ☑ performs file I/O, ☑ utilizes Cryptography, ☑ utilizes a network protocol, ☑ performs arithmetic operations, ☑ constructs LDAP queries, ☑ utilizes Forms Authentication, ☑ constructs SQL queries, ☑ constructs XML data blobs |

---

#### 2.5.3 Sub-component 2.1：Authentication Service

> 在 Application Server 下右键 → Add Sub-component

| 字段 | 值 |
|------|-----|
| **Name** | Authentication Service |
| **Description** | Handles user login authentication, credential verification, session token generation, and role-based access control enforcement. Runs within the Application Server process. |
| **Service Type** | Windows Service |
| **Technology** | .NET |
| **Run As** | AuthServiceIdentity |
| **Roles** | AuthServiceIdentity |
| **Data** | UserAccount |
| **Relevancies** | *(勾选)* ☑ utilizes Cryptography, ☑ constructs LDAP queries, ☑ utilizes Forms Authentication |

---

#### 2.5.4 Sub-component 2.2：Payroll Engine

> 在 Application Server 下右键 → Add Sub-component

| 字段 | 值 |
|------|-----|
| **Name** | Payroll Engine |
| **Description** | Core payroll calculation module: computes net pay from base salary, bonuses, and deductions. Runs only during designated payroll cycles. Requires dual-approval workflow before disbursement. |
| **Service Type** | Windows Service |
| **Technology** | .NET |
| **Run As** | AppServerIdentity |
| **Roles** | AppServerIdentity |
| **Data** | Payroll, Employee |
| **Relevancies** | *(勾选)* ☑ performs file I/O, ☑ performs arithmetic operations, ☑ constructs SQL queries |

---

#### 2.5.5 Component 3：Database Server

| 字段 | 值 |
|------|-----|
| **Name** | Database Server |
| **Description** | Centralized relational database storing all HR data. Only accessible by the Application Server — no direct client access. Runs on a dedicated server within the LAN. |
| **Service Type** | Database |
| **Technology** | SQL Server |
| **Run As** | DBServerIdentity |
| **Roles** | DBServerIdentity |
| **Data** | Employee, UserAccount, Payroll, LeaveRecord, Visitor, AuditLog, Department, JobPosting, Candidate |
| **Relevancies** | *(勾选)* ☑ performs file I/O, ☑ utilizes a network protocol, ☑ constructs SQL queries |

---

### 2.5.6 Service Type 映射 + Relevancies 总览

> 以下是 TAM 2.1.2 全部 11 项 Relevancies 在每个 Component 上的勾选分布

| Relevancy | Desktop Client | App Server | Auth Service | Payroll Engine | DB Server |
|-----------|:---:|:---:|:---:|:---:|:---:|
| utilizes C/C++ code | ☐ | ☐ | ☐ | ☐ | ☐ |
| performs file I/O | ☐ | ☑ | ☐ | ☑ | ☑ |
| exposes a Web browser interface | ☐ | ☐ | ☐ | ☐ | ☐ |
| utilizes Cryptography | ☐ | ☑ | ☑ | ☐ | ☐ |
| utilizes a network protocol | ☑ | ☑ | ☐ | ☐ | ☑ |
| utilizes HTTP | ☐ | ☐ | ☐ | ☐ | ☐ |
| performs arithmetic operations | ☐ | ☑ | ☐ | ☑ | ☐ |
| constructs LDAP queries | ☐ | ☑ | ☑ | ☐ | ☐ |
| utilizes Forms Authentication | ☑ | ☑ | ☑ | ☐ | ☐ |
| constructs SQL queries | ☐ | ☑ | ☐ | ☑ | ☑ |
| constructs XML data blobs | ☐ | ☑ | ☐ | ☐ | ☐ |

---

### 2.6 External Dependencies

> TAM 路径：`Application Decomposition → External Dependencies`
> 操作：右键 → Add External Dependency
> 字段：Name / Description / Dependency Type（下拉，与 Service Type 共用同一组选项）

| # | Name | Description | Dependency Type |
|---|------|-------------|:--:|
| 1 | **Corporate Active Directory** | Enterprise directory service (LDAP/Kerberos) for user identity management and SSO integration. Runs on domain controllers within the LAN. | Windows Service |
| 2 | **Email Notification Service** | Internal SMTP server for sending leave approval notifications, interview invitations, and system alerts to employees. | Windows Service |
| 3 | **File Storage Server** | Network shared storage (SMB/CIFS) for storing candidate resumes, employee documents, and generated reports. | File Service |

> 注：External Dependencies 不在我们控制范围内，但它们代表额外的攻击面。Trust Level 在 TAM 中通过 Dependency Type 隐式表达。

---

## 3. Application Use Cases

> TAM 路径：`Application Use Cases`
> 操作：右键 → Add Use Case
> 每个 Use Case 有 5 个部分：Name / Description / Roles / Business Objectives / Net Data Effect

---

### UC-01：User Authentication

| 字段 | 值 |
|------|-----|
| **Name** | User Authentication |
| **Description** | User launches the desktop client and provides credentials (username/password). The system verifies credentials via the Authentication Service, creates a session, and loads the role-specific interface. On failure, the system logs the attempt and denies access. |
| **Roles** | System Administrator, HR Specialist, HR Finance, Security Guard, HR Manager, Employee, Recruiter |
| **Business Objectives** | Role-Based Access Control, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| UserAccount | ☐ | ☑ | ☐ | ☐ |

---

### UC-02：Employee Information Management

| 字段 | 值 |
|------|-----|
| **Name** | Employee Information Management |
| **Description** | HR Specialist creates new employee records (onboarding), searches and views existing records, updates employee information (department, position, contact), and processes offboarding (deactivation). All modifications are logged to AuditLog. |
| **Roles** | HR Specialist, HR Manager |
| **Business Objectives** | Employee Data Confidentiality, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Employee | ☑ | ☑ | ☑ | ☐ |
| Department | ☐ | ☑ | ☐ | ☐ |
| AuditLog | ☑ | ☐ | ☐ | ☐ |

---

### UC-03：Payroll Calculation & Disbursement

| 字段 | 值 |
|------|-----|
| **Name** | Payroll Calculation & Disbursement |
| **Description** | HR Finance triggers payroll calculation. The Payroll Engine computes net pay (base + bonus - deductions) for all employees. HR Finance reviews the results, makes adjustments if needed, and confirms disbursement. Requires secondary approval from another HR Finance member before finalization. |
| **Roles** | HR Finance, HR Manager |
| **Business Objectives** | Payroll Integrity, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Payroll | ☑ | ☑ | ☑ | ☐ |
| Employee | ☐ | ☑ | ☐ | ☐ |
| AuditLog | ☑ | ☐ | ☐ | ☐ |

---

### UC-04：Visitor Registration & Query

| 字段 | 值 |
|------|-----|
| **Name** | Visitor Registration & Query |
| **Description** | Security Guard registers a visitor upon arrival (name, ID, host employee, purpose, badge number). At departure, the guard records check-out time. Guards can query visitor history by date, host employee, or visitor name. |
| **Roles** | Security Guard, HR Manager |
| **Business Objectives** | Employee Data Confidentiality, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Visitor | ☑ | ☑ | ☑ | ☐ |
| Employee | ☐ | ☑ | ☐ | ☐ |

---

### UC-05：Leave Application & Approval

| 字段 | 值 |
|------|-----|
| **Name** | Leave Application & Approval |
| **Description** | Employee submits a leave application (type, dates, reason). HR Specialist reviews and approves or rejects the request. The system updates the leave record status and notifies the employee via email. |
| **Roles** | Employee, HR Specialist, HR Manager |
| **Business Objectives** | Employee Data Confidentiality, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| LeaveRecord | ☑ | ☑ | ☑ | ☐ |

---

### UC-06：System Configuration & Maintenance

| 字段 | 值 |
|------|-----|
| **Name** | System Configuration & Maintenance |
| **Description** | System Administrator manages user accounts (create, disable, reset passwords), configures role assignments, sets system parameters (session timeout, password policy), and performs maintenance operations (data backup, log archival). |
| **Roles** | System Administrator |
| **Business Objectives** | Role-Based Access Control, System Availability, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| UserAccount | ☑ | ☑ | ☑ | ☑ |
| AuditLog | ☐ | ☑ | ☐ | ☐ |

---

### UC-07：Business Overview Dashboard

| 字段 | 值 |
|------|-----|
| **Name** | Business Overview Dashboard |
| **Description** | HR Manager accesses the dashboard to view aggregated business metrics: headcount by department, payroll summaries, leave statistics, visitor trends, and recruitment pipeline status. All data is read-only; no modifications are permitted. |
| **Roles** | HR Manager |
| **Business Objectives** | Employee Data Confidentiality |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Employee | ☐ | ☑ | ☐ | ☐ |
| Payroll | ☐ | ☑ | ☐ | ☐ |
| LeaveRecord | ☐ | ☑ | ☐ | ☐ |
| Visitor | ☐ | ☑ | ☐ | ☐ |
| Department | ☐ | ☑ | ☐ | ☐ |
| JobPosting | ☐ | ☑ | ☐ | ☐ |
| Candidate | ☐ | ☑ | ☐ | ☐ |

---

### UC-08：Audit Log Review

| 字段 | 值 |
|------|-----|
| **Name** | Audit Log Review |
| **Description** | System Administrator queries and reviews the audit log to investigate security incidents, track suspicious activities, or generate compliance reports. Supports filtering by date range, user, action type, and target object. |
| **Roles** | System Administrator |
| **Business Objectives** | Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| AuditLog | ☐ | ☑ | ☐ | ☐ |

---

### UC-09：Password Change

| 字段 | 值 |
|------|-----|
| **Name** | Password Change |
| **Description** | Any authenticated user can change their own password. System Administrator can reset passwords for any user account. The system enforces password complexity policy and logs the change event. |
| **Roles** | System Administrator, HR Specialist, HR Finance, Security Guard, HR Manager, Employee, Recruiter |
| **Business Objectives** | Role-Based Access Control, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| UserAccount | ☐ | ☑ | ☑ | ☐ |

---

### UC-10：Recruitment Management

| 字段 | 值 |
|------|-----|
| **Name** | Recruitment Management |
| **Description** | Recruiter creates job postings (title, requirements, deadline), reviews incoming candidate applications, updates interview status (scheduled, passed, rejected), and processes final hiring decisions. HR Manager can view recruitment pipeline metrics. |
| **Roles** | Recruiter, HR Manager |
| **Business Objectives** | Employee Data Confidentiality, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| JobPosting | ☑ | ☑ | ☑ | ☑ |
| Candidate | ☑ | ☑ | ☑ | ☐ |
| Department | ☐ | ☑ | ☐ | ☐ |

---

### UC-11：Dual Approval（扩展 UC-03）

| 字段 | 值 |
|------|-----|
| **Name** | Dual Approval |
| **Description** | When HR Finance finalizes a payroll run, a second HR Finance member must review and approve before disbursement. This is a mandatory segregation-of-duties control for payroll integrity. |
| **Roles** | HR Finance |
| **Business Objectives** | Payroll Integrity, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Payroll | ☐ | ☑ | ☑ | ☐ |
| AuditLog | ☑ | ☐ | ☐ | ☐ |

---

### UC-12：Data Backup（扩展 UC-06）

| 字段 | 值 |
|------|-----|
| **Name** | Data Backup |
| **Description** | System Administrator performs scheduled or manual full/incremental backups of the HRMS database to the File Storage Server. Ensures disaster recovery capability. |
| **Roles** | System Administrator |
| **Business Objectives** | System Availability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| *(全部 Data)* | ☐ | ☑ | ☐ | ☐ |

---

### UC-13：Log Archival（扩展 UC-06）

| 字段 | 值 |
|------|-----|
| **Name** | Log Archival |
| **Description** | System Administrator archives old audit logs to the File Storage Server to free database space. Archived logs remain accessible for compliance audits. |
| **Roles** | System Administrator |
| **Business Objectives** | Auditability, System Availability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| AuditLog | ☐ | ☑ | ☐ | ☑ |

---

### UC-14：Employee Onboarding（扩展 UC-02）

| 字段 | 值 |
|------|-----|
| **Name** | Employee Onboarding |
| **Description** | HR Specialist processes a new hire: creates Employee record, provisions UserAccount, assigns department and role. May trigger email notification to IT for equipment setup. |
| **Roles** | HR Specialist |
| **Business Objectives** | Employee Data Confidentiality, Role-Based Access Control, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Employee | ☑ | ☐ | ☐ | ☐ |
| UserAccount | ☑ | ☐ | ☐ | ☐ |
| Department | ☐ | ☑ | ☐ | ☐ |
| AuditLog | ☑ | ☐ | ☐ | ☐ |

---

### UC-15：Employee Offboarding（扩展 UC-02）

| 字段 | 值 |
|------|-----|
| **Name** | Employee Offboarding |
| **Description** | HR Specialist processes employee departure: updates Employee status to inactive, disables UserAccount, archives personnel records. May trigger email notification to IT for access revocation. |
| **Roles** | HR Specialist |
| **Business Objectives** | Employee Data Confidentiality, Role-Based Access Control, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Employee | ☐ | ☑ | ☑ | ☐ |
| UserAccount | ☐ | ☑ | ☑ | ☐ |
| AuditLog | ☑ | ☐ | ☐ | ☐ |

---

### UC-16：Email Notification（扩展 UC-05）

| 字段 | 值 |
|------|-----|
| **Name** | Email Notification |
| **Description** | System automatically sends email notifications via the internal SMTP server for key events: leave application submitted, leave approved/rejected, interview scheduled, onboarding/offboarding processed. |
| **Roles** | *(system-triggered, no user role)* |
| **Business Objectives** | System Availability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| *(none — reads from related UC and sends via Email Service)* | ☐ | ☐ | ☐ | ☐ |

---

### UC-17：Post Job（扩展 UC-10）

| 字段 | 值 |
|------|-----|
| **Name** | Post Job |
| **Description** | Recruiter creates and publishes a new job posting: defines job title, department, requirements, and application deadline. The posting becomes visible to Employee users for internal referral. |
| **Roles** | Recruiter |
| **Business Objectives** | Employee Data Confidentiality, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| JobPosting | ☑ | ☐ | ☐ | ☐ |
| Department | ☐ | ☑ | ☐ | ☐ |

---

### UC-18：Schedule Interview（扩展 UC-10）

| 字段 | 值 |
|------|-----|
| **Name** | Schedule Interview |
| **Description** | Recruiter reviews candidate applications, updates interview status (scheduled, passed, rejected), and triggers email notification to the candidate. HR Manager can view interview pipeline progress. |
| **Roles** | Recruiter, HR Manager |
| **Business Objectives** | Employee Data Confidentiality, Auditability |

**Net Data Effect：**

| Data | Create | Read | Update | Delete |
|------|:---:|:---:|:---:|:---:|
| Candidate | ☐ | ☑ | ☑ | ☐ |
| AuditLog | ☑ | ☐ | ☐ | ☐ |

---

### 3.1 Use Cases 总览速查

| # | Name | Roles | Net Data Effect (summary) |
|---|------|-------|--------------------------|
| UC-01 | User Authentication | All 7 user roles | R: UserAccount |
| UC-02 | Employee Info Management | HR Specialist, HR Manager | CRU: Employee; R: Department; C: AuditLog |
| UC-03 | Payroll Calculation | HR Finance, HR Manager | CRU: Payroll; R: Employee; C: AuditLog |
| UC-04 | Visitor Registration | Security Guard, HR Manager | CRU: Visitor; R: Employee |
| UC-05 | Leave Application | Employee, HR Specialist, HR Manager | CRU: LeaveRecord |
| UC-06 | System Configuration | System Administrator | CRUD: UserAccount; R: AuditLog |
| UC-07 | Business Dashboard | HR Manager | R: all 7 data entities |
| UC-08 | Audit Log Review | System Administrator | R: AuditLog |
| UC-09 | Password Change | All 7 user roles | RU: UserAccount |
| UC-10 | Recruitment Management | Recruiter, HR Manager | CRUD: JobPosting; CRU: Candidate; R: Department |
| UC-11 | Dual Approval | HR Finance | RU: Payroll; C: AuditLog |
| UC-12 | Data Backup | System Administrator | R: all data |
| UC-13 | Log Archival | System Administrator | RD: AuditLog |
| UC-14 | Employee Onboarding | HR Specialist | C: Employee, UserAccount, AuditLog; R: Department |
| UC-15 | Employee Offboarding | HR Specialist | RU: Employee, UserAccount; C: AuditLog |
| UC-16 | Email Notification | *(system)* | *(none)* |
| UC-17 | Post Job | Recruiter | C: JobPosting; R: Department |
| UC-18 | Schedule Interview | Recruiter, HR Manager | RU: Candidate; C: AuditLog |

---

### 3.2 Call Graph（Phase 3 在 TAM 中绘制）

> 完成 Use Cases 定义后，TAM 底部有 Call Graph 画布，用于可视化每个 Use Case 的调用流程。
> **Phase 1 不画**，但理解要素即可：Caller → Callee → Data Flow → Trust Boundary

| 要素 | 说明 |
|------|------|
| **Caller** | 发起方（User Role 或 Component） |
| **Callee** | 被调用方（Component） |
| **Data Flow** | 传输的数据及方向 |
| **Trust Boundary** | 跨越信任边界的标记 |
| **Impersonation** | Caller 是否以另一个身份执行 |

---

## 4. Threats

> TAM 路径：`Threats`
> TAM 使用 CIA 三元组，非 STRIDE
> 操作：`Tools → Generate Threats` 自动生成，然后手动审查

TAM 自动为每个 (Caller, Component, Data) 组合生成 CIA 威胁：

| 威胁维度 | 含义 | HRMS 中典型示例 |
|---------|------|---------------|
| **Confidentiality** | 数据是否会被未授权者读取 | 普通员工能否读到他人薪资？ |
| **Integrity** | 数据是否会被未授权者修改 | HR 专员能否篡改工资数据？ |
| **Availability** | 系统/数据是否持续可用 | 数据库宕机后系统能否恢复？ |

> 详细威胁清单在 Phase 3 产出，Phase 1 先理解 CIA 三维即可。

---

## 5. Attack Library

> TAM 路径：`Attack Library`
> `Tools → Attack Library` 可导入默认攻击库，TAM 自带一套攻击模板

### 5.1 Attacks（攻击类型）

TAM 攻击库结构为：**Exploit（攻击） → Cause（漏洞） → Fix（缓解措施）**

| Attack | Target | Vulnerability | Countermeasure |
|--------|--------|---------------|----------------|
| **SQL Injection** | Database Server | Unsanitized user input in SQL queries | Parameterized queries, input validation |
| **Credential Brute Force** | Authentication Service | Weak password policy, no lockout | Account lockout, strong password policy, rate limiting |
| **Privilege Escalation** | Application Server | Insufficient role checks in business logic | Server-side RBAC enforcement per request |
| **Eavesdropping** | Desktop Client ↔ App Server | Unencrypted TCP/IP traffic on LAN | TLS/SSL encryption for all client-server communication |
| **Data Tampering in Transit** | App Server ↔ Database Server | No integrity check on SQL responses | Use encrypted connections (TLS), checksums |
| **Unauthorized Direct DB Access** | Database Server | Weak DB credentials, no IP restriction | DB firewall rules, strong DB account passwords, IP whitelist |
| **Insider Threat — Payroll Fraud** | Payroll Engine | Single person controls entire payroll flow | Segregation of duties, dual approval for payroll disbursement |
| **Session Hijacking** | Desktop Client | Long-lived session tokens, no re-authentication | Session timeout, re-authentication for sensitive operations |
| **Resume Malware Upload** | File Storage Server | No file type/scan validation | Antivirus scanning, file type whitelist, size limits |

### 5.2 Relevancies → Attack 自动映射

> TAM 逻辑：Component 上勾选了哪些**行为特征**，TAM 自动从 Attack Library 匹配对应的 Attack。
> 例如：勾了 "constructs SQL queries" → 自动关联 SQL Injection

| 行为特征 | 自动关联的 Attack | 涉及的 Component |
|----------|-----------------|------------------|
| constructs SQL queries | SQL Injection | App Server, Payroll Engine, DB Server |
| utilizes Forms Authentication | Credential Brute Force | Desktop Client, App Server, Auth Service |
| constructs LDAP queries | LDAP Injection | App Server, Auth Service |
| utilizes a network protocol | Eavesdropping, Data Tampering in Transit | Desktop Client, App Server, DB Server |
| performs file I/O | Path Traversal, Malware Upload | App Server, Payroll Engine, DB Server |
| utilizes Cryptography | Weak Cryptography, Key Leakage | App Server, Auth Service |
| performs arithmetic operations | Integer Overflow, Business Logic Abuse | App Server, Payroll Engine |
| constructs XML data blobs | XML Injection, XXE | App Server |

---

## 6. Phase 1 产出小结

对应作业要求的覆盖情况：

| 作业要求 | TAM 2.1.2 对应位置 | 状态 |
|---------|-------------------|:--:|
| ① 用户描述 | Roles → User Roles (7个) + Service Roles (3个) | ✅ |
| ② 架构描述 | Components (4个) + External Dependencies (3个) + Data (9个) | ✅ |
| ④ 安全要求（部分） | Business Objectives (5条) + Data Access Control Matrix | ✅ |
| ③ UML 用例图 | Application Use Cases (10个) → Phase 2 画图 | ⏳ Phase 2 |
| ⑤ 数据流图 | Calls 细化 → Phase 3 TAM 可视化 | ⏳ Phase 3 |

---

## 7. TAM 操作顺序速查

```
TAM 导航树从上到下，严格按此顺序：

1. Business Objectives        → 右键 Add，填 5 条
2. Roles → User Roles         → 右键 Add，填 7 个
3. Roles → Service Roles      → 右键 Add，填 3 个
4. Data                       → 右键 Add，填 9 个
5. [菜单] Data Access Control Matrix → 逐个单元格设 CRUD
6. Components                 → 右键 Add，填 3 个组件 + 2 个子组件
7. External Dependencies      → 右键 Add，填 3 个
8. Application Use Cases      → 右键 Add，填 10 个
9. [菜单] Tools → Generate Threats → 自动生成 CIA 威胁
10. Attack Library            → Tools → Attack Library → 导入默认库 → 逐组件设 Relevancies
```

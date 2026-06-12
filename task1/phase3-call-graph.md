# Phase 3：TAM Call 逐章录入指南

> 每个 UC → 右键 → Add Call → 弹出属性窗口 → 按下表逐条填写

---

## TAM Call 字段速查

| 字段 | 类型 | 说明 |
|------|------|------|
| **Caller** | 选择 | 从 Roles 或 Components 中选择调用发起方 |
| **Action** | 文本（必填） | 调用动作名称 |
| **Component** | 选择 | 被调用的目标组件 |
| **Description** | 多行文本 | 调用说明 |
| **Impersonate Caller** / **Use Fixed Identity** | 单选 | 身份传递方式 |
| **Data Sent** | 多选 Data | 调用者发送的数据 |
| **Data Received** | 多选 Data | 调用者接收的数据 |
| **Data Effect** | CRUD 复选框 + Data | 这次调用对哪些数据做了增删改查 |

---

## UC-01：User Authentication

**右键 UC-01 → Add Call**，共 4 条。

### Call 1：用户输入凭证

| 字段 | 值 |
|------|-----|
| **Caller** | *(任意 User Role)* |
| **Action** | Submit Credentials |
| **Component** | Desktop Client |
| **Description** | User enters username and password into the desktop client login form. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | *(none)* |
| **Data Received** | *(none)* |
| **Data Effect** | *(none)* |

### Call 2：客户端发送认证请求

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Authentication Request |
| **Component** | Application Server |
| **Description** | Desktop client sends username and password to Application Server for verification. Crosses Trust Boundary ①. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | UserAccount (Username, Password) |
| **Data Received** | *(SessionToken, RoleInfo)* |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | UserAccount |

### Call 3：查询数据库验证密码

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Verify Credentials Against Database |
| **Component** | Database Server |
| **Description** | Auth Service queries UserAccount table to verify password hash. Crosses Trust Boundary ②. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | *(SQL query: SELECT PasswordHash, Role FROM UserAccount WHERE Username=?)* |
| **Data Received** | UserAccount (PasswordHash, Role) |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | UserAccount |

### Call 4：AD 集成认证（可选）

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Authenticate via LDAP |
| **Component** | Corporate Active Directory |
| **Description** | If AD integration is enabled, authenticate user credentials against Active Directory via LDAP bind. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | UserAccount (Username, Password) |
| **Data Received** | *(LDAP Bind Result)* |
| **Data Effect** | *(none)* |

---

## UC-02：Employee Information Management

**右键 UC-02 → Add Call**，共 6 条。

### Call 1：HR Specialist 查询/操作员工

| 字段 | 值 |
|------|-----|
| **Caller** | HR Specialist |
| **Action** | Manage Employee Records |
| **Component** | Desktop Client |
| **Description** | HR Specialist searches, views, creates, or updates employee records through the desktop client UI. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | *(none)* |
| **Data Received** | *(none)* |
| **Data Effect** | *(none — UI only)* |

### Call 2：客户端发送员工数据请求

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Employee Operation Request |
| **Component** | Application Server |
| **Description** | Client sends employee search/create/update request to App Server. Crosses TB-01. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Employee (SearchQuery / NewData / UpdatedData) |
| **Data Received** | Employee (Record / ResultList / Confirmation) |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☑ | ☑ | ☐ | Employee |
| ☐ | ☑ | ☐ | ☐ | Department |

### Call 3：App Server 执行数据库操作

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Employee DB Operation |
| **Component** | Database Server |
| **Description** | App Server executes SQL for employee CRUD and writes audit log. Crosses TB-02. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Employee, Department |
| **Data Received** | Employee, Department |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☑ | ☑ | ☐ | Employee |
| ☐ | ☑ | ☐ | ☐ | Department |
| ☑ | ☐ | ☐ | ☐ | AuditLog |

### Call 4：HR Manager 查看

| 字段 | 值 |
|------|-----|
| **Caller** | HR Manager |
| **Action** | View Employee Overview |
| **Component** | Desktop Client |
| **Description** | HR Manager views employee list and records (read-only). |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | *(none)* |
| **Data Received** | *(none)* |
| **Data Effect** | *(none — UI only)* |

### Call 5：客户端发送查看请求

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Employee View Request |
| **Component** | Application Server |
| **Description** | Client sends read-only query for employee data. Crosses TB-01. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Employee (SearchQuery), Department (Filter) |
| **Data Received** | Employee (ResultList) |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Employee |
| ☐ | ☑ | ☐ | ☐ | Department |

### Call 6：App Server 执行查询

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Employee View Query |
| **Component** | Database Server |
| **Description** | App Server queries Employee and Department tables. Crosses TB-02. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Employee, Department |
| **Data Received** | Employee, Department |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Employee |
| ☐ | ☑ | ☐ | ☐ | Department |

---

## UC-03：Payroll Calculation & Disbursement

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | HR Finance |
| **Action** | Initiate Payroll Calculation |
| **Component** | Desktop Client |
| **Description** | HR Finance triggers payroll run. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | *(none)* |
| **Data Received** | *(none)* |
| **Data Effect** | *(none)* |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Payroll Calculation Request |
| **Component** | Application Server |
| **Description** | Client sends payroll run command to App Server. Crosses TB-01. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Payroll (RunCommand, Month, Department) |
| **Data Received** | Payroll (ResultList) |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Payroll |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Payroll Calculation |
| **Component** | Payroll Engine |
| **Description** | App Server delegates calculation to Payroll Engine sub-component (same process). |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Employee (SalaryBase, Bonus, Deduction) |
| **Data Received** | Payroll (CalculatedNetPay) |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☑ | ☑ | ☐ | Payroll |
| ☐ | ☑ | ☐ | ☐ | Employee |

### Call 4

| 字段 | 值 |
|------|-----|
| **Caller** | Payroll Engine |
| **Action** | Persist Payroll Results |
| **Component** | Database Server |
| **Description** | Payroll Engine writes calculated payroll and audit log to DB. Crosses TB-02. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Payroll, Employee |
| **Data Received** | *(DB Response)* |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☑ | ☑ | ☐ | Payroll |
| ☐ | ☑ | ☐ | ☐ | Employee |
| ☑ | ☐ | ☐ | ☐ | AuditLog |

### Call 5：HR Manager 查看（同 UC-02 Call 4 模式）

| 字段 | 值 |
|------|-----|
| **Caller** | HR Manager |
| **Action** | View Payroll Summary |
| **Component** | Desktop Client |
| **Description** | HR Manager views aggregated payroll summary. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | *(none)* |
| **Data Received** | *(none)* |
| **Data Effect** | *(none)* |

### Call 6

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Payroll Summary Request |
| **Component** | Application Server |
| **Description** | Client sends payroll summary query. Crosses TB-01. |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Payroll (SummaryQuery) |
| **Data Received** | Payroll (AggregatedSummary) |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Payroll |

### Call 7

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Payroll Summary Query |
| **Component** | Database Server |
| **Description** | App Server queries aggregated payroll data. Crosses TB-02. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Payroll |
| **Data Received** | Payroll |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Payroll |

---

## UC-04：Visitor Registration & Query

> 结构同 UC-02，角色换 Security Guard / HR Manager，Data 换 Visitor

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | Security Guard |
| **Action** | Manage Visitor Records |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Visitor Operation Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Visitor (NewData / SearchQuery / CheckOutUpdate) |
| **Data Received** | Visitor (Record / Confirmation) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Visitor DB Operation |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Visitor, Employee |
| **Data Received** | Visitor, Employee |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☑ | ☑ | ☐ | Visitor |
| ☐ | ☑ | ☐ | ☐ | Employee |

### Call 4

| 字段 | 值 |
|------|-----|
| **Caller** | HR Manager |
| **Action** | View Visitor History |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 5

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Visitor View Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Visitor (HistoryQuery) |
| **Data Received** | Visitor (HistoryList) |

### Call 6

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Visitor View Query |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Visitor |
| **Data Received** | Visitor |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Visitor |

---

## UC-05：Leave Application & Approval

### Call 1：Employee 提交请假

| 字段 | 值 |
|------|-----|
| **Caller** | Employee |
| **Action** | Submit Leave Application |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Leave Application |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | LeaveRecord (Type, StartDate, EndDate, Reason) |
| **Data Received** | LeaveRecord (SubmissionConfirmation) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Persist Leave Application |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | LeaveRecord |
| **Data Received** | *(DB Response)* |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☐ | ☐ | ☐ | LeaveRecord |

### Call 4：HR Specialist 审批

| 字段 | 值 |
|------|-----|
| **Caller** | HR Specialist |
| **Action** | Approve or Reject Leave |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 5

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Approval Decision |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | LeaveRecord (Status, ApproverID, ApprovedTime) |
| **Data Received** | LeaveRecord (Confirmation) |

### Call 6

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Update Leave Status in DB |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | LeaveRecord |
| **Data Received** | *(DB Response)* |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☑ | ☐ | LeaveRecord |

### Call 7：发送邮件通知

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Send Leave Notification Email |
| **Component** | Email Notification Service |
| **Description** | System auto-sends email to employee with approval result. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | *(Email: To, Subject, Body)* |
| **Data Received** | *(SMTP Response)* |
| **Data Effect** | *(none)* |

### Call 8：HR Manager 查看

| 字段 | 值 |
|------|-----|
| **Caller** | HR Manager |
| **Action** | View Leave History |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 9

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Leave Query Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | LeaveRecord (HistoryQuery) |
| **Data Received** | LeaveRecord (HistoryList) |

### Call 10

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Leave Query |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | LeaveRecord |
| **Data Received** | LeaveRecord |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | LeaveRecord |

---

## UC-06：System Configuration & Maintenance

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | System Administrator |
| **Action** | Manage System Configuration |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Configuration Operation |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | UserAccount (CRUD), AuditLog (Query) |
| **Data Received** | UserAccount (Result), AuditLog (Result) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Config DB Operation |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | UserAccount, AuditLog |
| **Data Received** | UserAccount, AuditLog |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☑ | ☑ | ☑ | UserAccount |
| ☐ | ☑ | ☐ | ☐ | AuditLog |

---

## UC-07：Business Overview Dashboard

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | HR Manager |
| **Action** | View Business Dashboard |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Dashboard Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | *(DashboardQuery: metric, date range, dept)* |
| **Data Received** | *(AggregatedDashboardData)* |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Dashboard Query |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Employee, Payroll, LeaveRecord, Visitor, Department, JobPosting, Candidate |
| **Data Received** | Employee, Payroll, LeaveRecord, Visitor, Department, JobPosting, Candidate |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Employee |
| ☐ | ☑ | ☐ | ☐ | Payroll |
| ☐ | ☑ | ☐ | ☐ | LeaveRecord |
| ☐ | ☑ | ☐ | ☐ | Visitor |
| ☐ | ☑ | ☐ | ☐ | Department |
| ☐ | ☑ | ☐ | ☐ | JobPosting |
| ☐ | ☑ | ☐ | ☐ | Candidate |

---

## UC-08：Audit Log Review

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | System Administrator |
| **Action** | Query Audit Logs |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Audit Log Query |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | AuditLog (Query: date, user, action) |
| **Data Received** | AuditLog (ResultSet) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Audit Log Query |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | AuditLog |
| **Data Received** | AuditLog |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | AuditLog |

---

## UC-09：Password Change

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | *(any User Role)* |
| **Action** | Request Password Change |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Password Change Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | UserAccount (OldPassword, NewPassword) |
| **Data Received** | UserAccount (Confirmation) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Update Password in DB |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | UserAccount |
| **Data Received** | UserAccount |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☑ | ☐ | UserAccount |
| ☑ | ☐ | ☐ | ☐ | AuditLog |

---

## UC-10：Recruitment Management

### Call 1：Recruiter 操作

| 字段 | 值 |
|------|-----|
| **Caller** | Recruiter |
| **Action** | Manage Recruitment |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Recruitment Operation |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | JobPosting (CRUD), Candidate (CRUD) |
| **Data Received** | JobPosting, Candidate |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Recruitment DB Operation |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | JobPosting, Candidate, Department |
| **Data Received** | JobPosting, Candidate, Department |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☑ | ☑ | ☑ | JobPosting |
| ☑ | ☑ | ☑ | ☐ | Candidate |
| ☐ | ☑ | ☐ | ☐ | Department |

### Call 4：HR Manager 查看

| 字段 | 值 |
|------|-----|
| **Caller** | HR Manager |
| **Action** | View Recruitment Pipeline |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 5

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Pipeline Query |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | JobPosting, Candidate |
| **Data Received** | JobPosting, Candidate |

### Call 6

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Pipeline Query |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | JobPosting, Candidate |
| **Data Received** | JobPosting, Candidate |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | JobPosting |
| ☐ | ☑ | ☐ | ☐ | Candidate |

---

## UC-11：Dual Approval

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | HR Finance |
| **Action** | Review and Approve Payroll |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Second Approval |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Payroll (ApprovalConfirm, BatchID) |
| **Data Received** | Payroll (ApprovalRecorded) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Update Payroll to Approved |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Payroll |
| **Data Received** | Payroll |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☑ | ☐ | Payroll |
| ☑ | ☐ | ☐ | ☐ | AuditLog |

---

## UC-12：Data Backup

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | System Administrator |
| **Action** | Initiate Data Backup |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Backup Command |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | *(BackupCommand: full/incremental, path)* |
| **Data Received** | *(BackupResult: size, time, status)* |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Database Backup |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | *(BACKUP DATABASE command)* |
| **Data Received** | *(Backup file data)* |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | *(all data entities)* |

### Call 4

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Write Backup to File Storage |
| **Component** | File Storage Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | *(Backup file data)* |
| **Data Received** | *(Write confirmation)* |
| **Data Effect** | *(none — external storage)* |

---

## UC-13：Log Archival

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | System Administrator |
| **Action** | Initiate Log Archival |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Archive Command |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | AuditLog (DateRange, ArchivePath) |
| **Data Received** | AuditLog (ArchiveResult: count, status) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Read and Delete Old Logs from DB |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | AuditLog |
| **Data Received** | AuditLog |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☑ | AuditLog |

### Call 4

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Write Archived Logs to File Storage |
| **Component** | File Storage Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | *(Archived log data)* |
| **Data Received** | *(Write confirmation)* |
| **Data Effect** | *(none)* |

---

## UC-14：Employee Onboarding

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | HR Specialist |
| **Action** | Process New Employee Onboarding |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Onboarding Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Employee (NewData), UserAccount (NewRequest) |
| **Data Received** | Employee (ID), UserAccount (ID), Confirmation |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Create Employee and Account in DB |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Employee, UserAccount, Department |
| **Data Received** | Employee, UserAccount, Department |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☐ | ☐ | ☐ | Employee |
| ☑ | ☐ | ☐ | ☐ | UserAccount |
| ☐ | ☑ | ☐ | ☐ | Department |
| ☑ | ☐ | ☐ | ☐ | AuditLog |

---

## UC-15：Employee Offboarding

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | HR Specialist |
| **Action** | Process Employee Offboarding |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Offboarding Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Employee (OffboardCommand), UserAccount (Deactivate) |
| **Data Received** | Confirmation |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Deactivate Employee and Account in DB |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Employee, UserAccount |
| **Data Received** | Employee, UserAccount |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☑ | ☐ | Employee |
| ☐ | ☑ | ☑ | ☐ | UserAccount |
| ☑ | ☐ | ☐ | ☐ | AuditLog |

---

## UC-16：Email Notification

> 仅 1 条 Call，系统自动触发，无用户角色。

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Send System Notification Email |
| **Component** | Email Notification Service |
| **Description** | System auto-sends email for leave results, interview invitations, onboarding/offboarding events. |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | *(Email content: To, Subject, Body)* |
| **Data Received** | *(SMTP Delivery Status)* |
| **Data Effect** | *(none)* |

---

## UC-17：Post Job

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | Recruiter |
| **Action** | Create Job Posting |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Post Job Request |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | JobPosting (Title, Dept, Requirements, Deadline) |
| **Data Received** | JobPosting (ID, Confirmation) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Insert Job Posting into DB |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | JobPosting, Department |
| **Data Received** | JobPosting, Department |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☑ | ☐ | ☐ | ☐ | JobPosting |
| ☐ | ☑ | ☐ | ☐ | Department |

---

## UC-18：Schedule Interview

### Call 1

| 字段 | 值 |
|------|-----|
| **Caller** | Recruiter |
| **Action** | Update Interview Status |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 2

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Interview Update |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Candidate (StatusUpdate, InterviewDate) |
| **Data Received** | Candidate (Confirmation) |

### Call 3

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Update Candidate Status in DB |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Candidate |
| **Data Received** | Candidate |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☑ | ☐ | Candidate |
| ☑ | ☐ | ☐ | ☐ | AuditLog |

### Call 4

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Send Interview Invitation Email |
| **Component** | Email Notification Service |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | *(Email: interview invitation)* |
| **Data Received** | *(SMTP Response)* |
| **Data Effect** | *(none)* |

### Call 5：HR Manager 查看

| 字段 | 值 |
|------|-----|
| **Caller** | HR Manager |
| **Action** | View Interview Pipeline |
| **Component** | Desktop Client |
| **Identity** | ☑ Impersonate Caller |

### Call 6

| 字段 | 值 |
|------|-----|
| **Caller** | Desktop Client |
| **Action** | Send Pipeline Query |
| **Component** | Application Server |
| **Identity** | ☑ Impersonate Caller |
| **Data Sent** | Candidate (PipelineQuery) |
| **Data Received** | Candidate (StatusList) |

### Call 7

| 字段 | 值 |
|------|-----|
| **Caller** | Application Server |
| **Action** | Execute Pipeline Query |
| **Component** | Database Server |
| **Identity** | ☐ Use Fixed Identity：**AppServerIdentity** |
| **Data Sent** | Candidate |
| **Data Received** | Candidate |
| **Data Effect** |

| Create | Read | Update | Delete | Application Data |
|:---:|:---:|:---:|:---:|---|
| ☐ | ☑ | ☐ | ☐ | Candidate |

---

## 完成检查清单

- [ ] UC-01：4 Calls ✓
- [ ] UC-02：6 Calls ✓
- [ ] UC-03：7 Calls ✓
- [ ] UC-04：6 Calls ✓
- [ ] UC-05：10 Calls ✓
- [ ] UC-06：3 Calls ✓
- [ ] UC-07：3 Calls ✓
- [ ] UC-08：3 Calls ✓
- [ ] UC-09：3 Calls ✓
- [ ] UC-10：6 Calls ✓
- [ ] UC-11：3 Calls ✓
- [ ] UC-12：4 Calls ✓
- [ ] UC-13：4 Calls ✓
- [ ] UC-14：3 Calls ✓
- [ ] UC-15：3 Calls ✓
- [ ] UC-16：1 Call ✓
- [ ] UC-17：3 Calls ✓
- [ ] UC-18：7 Calls ✓
- [ ] **总计：79 Calls**

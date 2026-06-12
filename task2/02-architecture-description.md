# 电子商务平台 — 系统架构描述

---

## 1. 架构概述

本系统采用 **B/S 七层架构**，面向公网 Web 用户，支持高并发、多商家、短视频内容分发与在线支付的完整电商业务。

```
                          INTERNET（不可信区域）
                               │
┌──────────────────────────────┼──────────────────────────────┐
│                    ┌─────────┴─────────┐                    │
│                    │   用户浏览器 (Chrome│                    │
│                    │   /Safari/Edge等)  │                    │
│                    └─────────┬─────────┘                    │
│                              │ HTTPS (TLS 1.3)              │
│              ╔═══════════════╧═══════════════╗              │
│              ║    信任边界 ①: Internet ↔ CDN ║              │
│              ╚═══════════════╤═══════════════╝              │
│                              ▼                               │
│         ┌────────────────────────────────────┐              │
│         │       CDN 边缘节点 (阿里云CDN)       │              │
│         │   静态资源 / 短视频流 / 商品图片     │              │
│         └────────────────┬───────────────────┘              │
│                          │ HTTPS (源站回源)                  │
│              ╔═══════════╧═══════════╗                      │
│              ║ 信任边界 ②: CDN ↔ 源站  ║                      │
│              ╚═══════════╤═══════════╝                      │
│                          ▼                                   │
├──────────────────────────────────────────────────────────────┤
│                    DMZ（半信任区域）                           │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Nginx 反向代理 + WAF                     │   │
│  │  ┌─────────────┐  ┌────────────┐  ┌───────────────┐  │   │
│  │  │ SSL 终结    │  │ 限流/限速   │  │ ModSecurity   │  │   │
│  │  │ (Let's      │  │ (leaky     │  │ (WAF 规则集)   │  │   │
│  │  │  Encrypt)   │  │  bucket)   │  │               │  │   │
│  │  └─────────────┘  └────────────┘  └───────────────┘  │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │ HTTP (内网)                        │
│              ╔══════════╧══════════╗                        │
│              ║ 信任边界 ③: DMZ→App ║                        │
│              ╚══════════╤══════════╝                        │
└──────────────────────────┼──────────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────┐
│           核心应用区（高信任区域，VPC 私有子网）              │
│                          ▼                                    │
│  ┌───────────────────────────────────────────────────┐      │
│  │                  API Gateway (Kong)                │      │
│  │       路由 / 认证 / 限流 / 日志 / 协议转换         │      │
│  └──────────────────────┬────────────────────────────┘      │
│                         │ gRPC / REST                        │
│     ┌───────────────────┼───────────────────┐               │
│     ▼                   ▼                   ▼               │
│  ┌────────┐  ┌────────────────┐  ┌──────────────────┐      │
│  │ 前端   │  │  业务微服务集群  │  │  管理后台服务     │      │
│  │ Web    │  │                │  │  (Admin Panel)   │      │
│  │ Server │  └───────┬────────┘  └────────┬─────────┘      │
│  │(NodeJS)│          │                    │                │
│  └────────┘     ┌────┴────────────────────┴────┐           │
│                 │     服务注册 & 配置中心        │           │
│                 │     (Nacos / Consul)          │           │
│                 └───────────────────────────────┘           │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    业务微服务集群                       │   │
│  │                                                       │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐  │   │
│  │  │ Product  │ │  Order   │ │ Payment  │ │  User   │  │   │
│  │  │ Service  │ │ Service  │ │ Service  │ │ Service │  │   │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬────┘  │   │
│  │  ┌────┴─────┐ ┌────┴─────┐ ┌────┴──────────┐        │   │
│  │  │ Merchant │ │  Video   │ │  Notification  │        │   │
│  │  │ Service  │ │ Service  │ │  Service       │        │   │
│  │  └──────────┘ └──────────┘ └────────────────┘        │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│              ╔══════════╧══════════╗                        │
│              ║ 信任边界 ④: App→Data ║                        │
│              ╚══════════╤══════════╝                        │
│                         ▼                                    │
├──────────────────────────────────────────────────────────────┤
│              数据层（最高信任区域）                            │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ MySQL    │ │ Redis    │ │ Elastic- │ │ MinIO/Object │   │
│  │ (主库+   │ │ (会话/   │ │ search   │ │ Storage      │   │
│  │  只读副本)│ │  热缓存)  │ │ (全文搜索)│ │ (视频/图片)  │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
└──────────────────────────────────────────────────────────────┘

                           ▼ 外部集成区
┌──────────────────────────────────────────────────────────────┐
│                     外部系统 (External)                       │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ 支付宝   │ │ 微信支付  │ │ 短信服务  │ │ OAuth        │   │
│  │ OpenAPI  │ │ Merchant │ │ (阿里云)  │ │ (微信/支付宝) │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
│                                                              │
│              ╔══════════════════════════════╗                │
│              ║ 信任边界 ⑤: App ↔ 外部系统   ║                │
│              ╚══════════════════════════════╝                │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. 架构决策记录 (ADR)

| 编号 | 决策项 | 选择 | 理由 |
|------|--------|------|------|
| ADR-1 | **架构模式** | B/S 七层微服务 | 公网访问，需水平扩展；视频、支付、订单为独立业务域，微服务解耦便于独立部署与故障隔离 |
| ADR-2 | **前端架构** | SPA (React) + SSR 首页 | SPA 提升交互体验；首页 SSR 保证 SEO 与首屏速度 |
| ADR-3 | **API 协议** | REST (对外) + gRPC (服务间) | REST 兼容性好；gRPC 低延迟适合微服务内部通信 |
| ADR-4 | **数据库** | MySQL 8.0 (InnoDB) | 支付与订单强事务需求 (ACID)；成熟的主从复制与分库分表方案 |
| ADR-5 | **缓存** | Redis Cluster | 会话存储、购物车热数据、分布式锁、限流计数器 |
| ADR-6 | **搜索引擎** | Elasticsearch | 商品全文搜索、短视频标签搜索、聚合筛选 |
| ADR-7 | **对象存储** | MinIO (私有部署) | 短视频文件、商品图片；兼容 S3 API，便于后续迁移云存储 |
| ADR-8 | **CDN** | 阿里云 CDN | 短视频流全国分发、静态资源就近加载 |
| ADR-9 | **反向代理** | Nginx + ModSecurity WAF | SSL 终结、限流、SQL 注入/XSS 攻击过滤 |
| ADR-10 | **API 网关** | Kong | 统一认证、限流、日志采集、协议转换 |
| ADR-11 | **服务治理** | Nacos | 服务注册发现、配置中心、健康检查 |
| ADR-12 | **消息队列** | RabbitMQ | 订单异步处理、支付回调削峰、通知推送解耦 |

---

## 3. 架构层次详解

### 3.1 表现层 (Presentation Tier) — 浏览器

| 属性 | 值 |
|------|-----|
| **类型** | SPA (Single Page Application) |
| **技术** | React 18 + TypeScript + Webpack/Vite |
| **运行环境** | 用户浏览器 (Chrome, Safari, Edge, Firefox) |
| **通信** | HTTPS → CDN (静态资源)；HTTPS → Nginx → API Gateway (API 请求) |
| **信任级别** | **不可信** — 任何用户可操纵浏览器端代码、请求参数与 Cookie |

**关键功能**：
- 商品搜索/浏览/详情展示
- 用户注册、登录（含 OAuth 第三方登录）
- 购物车管理（未登录存 LocalStorage，登录后同步 Redis）
- 下单支付（调起支付宝/微信收银台）
- 短视频流播放（HLS 自适应码率）
- 个人中心（订单、收藏、评价、地址管理）

### 3.2 内容分发层 (CDN Tier)

| 属性 | 值 |
|------|-----|
| **类型** | 内容分发网络 |
| **技术** | 阿里云 CDN + 又拍云（视频专用） |
| **缓存策略** | 静态资源 (JS/CSS/图片) 缓存 7 天；短视频 HLS 分片缓存 24 小时 |
| **回源策略** | 缓存未命中时 HTTPS 回源到 Nginx |
| **信任级别** | **低信任** — CDN 节点分布全国，仅缓存公开可读内容 |

### 3.3 网关层 (Gateway Tier) — DMZ

| 属性 | 值 |
|------|-----|
| **类型** | 反向代理 + Web 应用防火墙 |
| **技术** | Nginx + ModSecurity + OpenResty (Lua 脚本) |
| **运行环境** | Linux VM × 2 (主备) |
| **信任级别** | **半信任** — 位于 DMZ，直接面对公网流量 |

**安全功能**：
- SSL/TLS 1.3 终结（Let's Encrypt 自动续期）
- 请求限流（漏桶算法：单 IP 100 req/s，API 接口 10 req/s）
- WAF 规则：SQL 注入签名、XSS payload 过滤、CSRF Token 校验
- IP 黑白名单（GeoIP 按国家限制非业务区域访问）
- 请求体大小限制（普通 API 10MB，视频上传 500MB）

### 3.4 API 网关层 (API Gateway Tier)

| 属性 | 值 |
|------|-----|
| **类型** | API 网关 |
| **技术** | Kong Gateway |
| **运行环境** | Docker 容器（Kubernetes Pod） |
| **信任级别** | **半信任** |

**功能**：
- 请求路由（URL Path → 后端微服务映射）
- JWT Token 统一校验（与 User Service 协同）
- 请求/响应日志采集（输出到 ELK）
- 上游健康检查与自动熔断（Circuit Breaker）
- 跨域 CORS 策略管理
- API 版本管理 (/v1/, /v2/)

### 3.5 应用层 (Application Tier) — 微服务集群

> 所有微服务以 Docker 容器部署于 Kubernetes 集群，每个服务独立数据库 schema，服务间通过 gRPC + RabbitMQ 通信。

#### 3.5.1 用户服务 (User Service)

| 属性 | 值 |
|------|-----|
| **职责** | 用户注册/登录、OAuth 对接、个人信息管理、地址管理、VIP 等级计算 |
| **技术栈** | Spring Boot / Go |
| **处理数据** | User, UserAddress |
| **协议** | REST (对外), gRPC (对内) |

#### 3.5.2 商品服务 (Product Service)

| 属性 | 值 |
|------|-----|
| **职责** | 商品 CRUD、分类管理、SKU 库存管理、商品搜索 (ES 同步) |
| **技术栈** | Spring Boot / Go |
| **处理数据** | Product, ProductCategory, 商品-ES 索引 |
| **协议** | REST (对外), gRPC (对内) |

#### 3.5.3 订单服务 (Order Service)

| 属性 | 值 |
|------|-----|
| **职责** | 购物车、订单创建、订单状态机 (待付款→已付款→已发货→已收货→已完成→已评价)、发货状态更新 |
| **技术栈** | Spring Boot / Go |
| **处理数据** | Cart, Order, OrderItem, Shipment |
| **协议** | REST (对外), gRPC (对内), RabbitMQ (订单事件) |

#### 3.5.4 支付服务 (Payment Service)

| 属性 | 值 |
|------|-----|
| **职责** | 对接支付宝/微信支付 API；发起支付请求、处理异步回调、支付流水记录、对账 |
| **技术栈** | Spring Boot / Go |
| **处理数据** | PaymentTransaction |
| **协议** | REST (对外), HTTPS (对接外部网关), RabbitMQ (回调通知) |

**安全关键点**：
- 回调签名验证（RSA/SM2）
- 回调幂等处理（防重放：nonce + timestamp）
- 金额二次校验（回调金额 vs 订单金额一致）
- 回调来源 IP 白名单

#### 3.5.5 商家服务 (Merchant Service)

| 属性 | 值 |
|------|-----|
| **职责** | 商家入驻审核、店铺管理、子账号管理、营收报表、提现申请 |
| **技术栈** | Spring Boot / Go |
| **处理数据** | MerchantStore |
| **协议** | REST (对外), gRPC (对内) |

#### 3.5.6 短视频服务 (Video Service)

| 属性 | 值 |
|------|-----|
| **职责** | 视频上传/转码/存储、视频流分发、视频-商品绑定、点赞/分享/播放统计 |
| **技术栈** | Go + FFmpeg (转码) |
| **处理数据** | Video, VideoInteraction, VideoProductLink |
| **协议** | REST (对外), gRPC (对内), HTTPS (CDN 回源) |

**转码流水线**：
```
商家上传 MP4 → 临时存储 → FFmpeg 转码 (1080p/720p/480p)
    → HLS 切片 (10s/segment) → 存入 MinIO → 更新视频状态 → CDN 预热
```

#### 3.5.7 通知服务 (Notification Service)

| 属性 | 值 |
|------|-----|
| **职责** | 短信验证码发送、订单状态邮件通知、促销推送 |
| **技术栈** | Go |
| **协议** | RabbitMQ (消费), HTTPS (对接阿里云短信), SMTP/TLS (邮件) |

#### 3.5.8 客服服务 (Customer Service)

| 属性 | 值 |
|------|-----|
| **职责** | 退款/退货审批、纠纷工单管理、买卖双方聊天记录查询 |
| **技术栈** | Spring Boot / Go |
| **处理数据** | Refund, DisputeTicket |
| **协议** | REST (对外), gRPC (对内) |

#### 3.5.9 管理后台服务 (Admin Service)

| 属性 | 值 |
|------|-----|
| **职责** | 商家审核、违规处理、会员规则配置、RBAC 权限管理、系统配置 |
| **技术栈** | Spring Boot / Go |
| **处理数据** | AuditLog, SystemConfig |
| **协议** | REST (仅内网/管理 VPN) |

### 3.6 数据层 (Data Tier)

| 组件 | 技术 | 用途 | 部署方式 |
|------|------|------|---------|
| **主数据库** | MySQL 8.0 InnoDB | 所有业务事务数据（用户、商品、订单、支付流水等） | 主库 + 2 只读副本，半同步复制 |
| **缓存** | Redis 7.0 Cluster | 用户会话 (Session)、购物车热数据、验证码 (TTL 5min)、API 限流计数、分布式锁 | 3 主 3 从，哨兵模式 |
| **搜索引擎** | Elasticsearch 8.x | 商品全文搜索、短视频标签搜索、聚合筛选、搜索日志分析 | 3 节点集群 |
| **对象存储** | MinIO | 短视频文件 (.m3u8 + .ts 分片)、商品图片、用户头像、评价上传文件 | 4 节点，纠删码模式 |
| **消息队列** | RabbitMQ 3.x | 订单状态变更事件、支付回调通知、视频转码任务、通知推送任务 | 3 节点镜像队列 |

---

## 4. 外部依赖

| 依赖 | 通信方式 | 方向 | 信任级别 | 说明 |
|------|---------|------|:--------:|------|
| **支付宝开放平台** | HTTPS REST API + 异步回调 | 双向 | **半信任** | 对接扫码支付、H5 支付；回调需 RSA 验签 |
| **微信支付商户平台** | HTTPS REST API + 异步回调 | 双向 | **半信任** | 对接 JSAPI 支付、Native 支付；回调需 APIv3 验签 |
| **阿里云短信服务** | HTTPS API | 出站 | **可信** | 发送注册/登录验证码、订单通知 |
| **SMTP 邮件服务** | SMTP over TLS (587) | 出站 | **可信** | 发送订单确认、促销通知邮件 |
| **OAuth 第三方登录** | HTTPS (OAuth 2.0 / OpenID Connect) | 双向 | **半信任** | 微信开放平台扫码登录、支付宝授权登录 |
| **阿里云 CDN** | HTTPS 回源 | 入站 | **低信任** | 短视频流与静态资源分发；仅缓存公开内容 |
| **Let's Encrypt** | ACME 协议 (HTTPS) | 出站 | **可信** | SSL 证书自动申请与续期 |

---

## 5. 服务角色（Service Identities）

| 服务角色 | 运行组件 | 权限边界 |
|---------|---------|---------|
| **nginx-worker** | Nginx 反向代理 | 绑定 80/443 端口，只读 SSL 证书目录 |
| **kong-gateway** | Kong API 网关 | 转发 API 请求，只读 JWT 公钥，不可访问数据库 |
| **svc-user** | User Service | 读写 User/UserAddress schema，发布用户事件到 RabbitMQ |
| **svc-product** | Product Service | 读写 Product/ProductCategory schema，管理 ES 商品索引 |
| **svc-order** | Order Service | 读写 Order/Cart/Shipment schema，发布订单事件 |
| **svc-payment** | Payment Service | 读写 PaymentTransaction schema，调用外部支付 API |
| **svc-merchant** | Merchant Service | 读写 MerchantStore schema |
| **svc-video** | Video Service | 读写 Video schema，读写 MinIO 视频存储 |
| **svc-notification** | Notification Service | 消费 RabbitMQ 通知事件，调用外部短信/邮件 API |
| **svc-cs** | Customer Service | 读写 Refund/DisputeTicket schema |
| **svc-admin** | Admin Service | 读写 AuditLog/SystemConfig schema，管理 RBAC 表 |
| **db-primary** | MySQL 主库 | 读写入站 schema，执行主从复制 |
| **redis-cluster** | Redis Cluster | 读写缓存数据，仅内网可达 |
| **es-cluster** | Elasticsearch Cluster | 管理搜索索引，仅内网可达 |
| **minio-cluster** | MinIO Object Storage | 管理对象存储 bucket，仅内网可达 |
| **ffmpeg-worker** | FFmpeg 转码 worker | 读上传文件，写转码后 HLS 分片到 MinIO |

---

## 6. 信任边界总览

```
Trust Boundary ①: Internet ↔ CDN
  - 公网用户浏览器 → CDN 边缘节点
  - 风险：CDN 缓存投毒、中间人攻击
  - 控制：HTTPS only, HSTS, CDN 回源验证, SRI (子资源完整性校验)

Trust Boundary ②: CDN ↔ 源站 (Nginx)
  - CDN 回源请求 → Nginx 反向代理
  - 风险：未授权回源、CDN 配置泄露
  - 控制：回源认证 Token, IP 白名单, HTTPS 回源

Trust Boundary ③: Internet/DMZ ↔ 核心应用区
  - Nginx → Kong → 微服务集群
  - 风险：WAF 绕过、API 未授权访问、DDoS
  - 控制：WAF 规则, JWT 认证, API 限流, 请求体验证

Trust Boundary ④: 应用区 ↔ 数据层
  - 微服务 → MySQL/Redis/ES/MinIO
  - 风险：SQL 注入、未授权数据访问、缓存穿透
  - 控制：最小权限数据库账户, 连接加密 TLS, 参数化查询, 网络策略 (Kubernetes NetworkPolicy)

Trust Boundary ⑤: 应用区 ↔ 外部系统
  - Payment Service → 支付网关
  - Notification Service → 短信/邮件
  - 风险：回调伪造、API Key 泄露、中间人攻击
  - 控制：HTTPS, API 签名, 回调验签, IP 白名单, 密钥保险箱 (Vault)

Trust Boundary ⑥: 管理后台 ↔ 核心业务
  - Admin Service → 各微服务数据
  - 风险：权限提升、内部人员恶意操作
  - 控制：OTP 二次验证, RBAC 细粒度权限, 全操作审计, IP 绑定
```

| 编号 | 边界名称 | 跨越方 | 核心安全控制 |
|------|---------|-------|------------|
| TB-01 | Internet ↔ CDN | Browser → CDN | HTTPS, HSTS, SRI |
| TB-02 | CDN ↔ 源站 | CDN → Nginx | 回源 Token, IP 白名单 |
| TB-03 | DMZ ↔ App | Nginx → Kong → Services | WAF, JWT, Rate Limit |
| TB-04 | App ↔ Data | Services → DB/Cache/Storage | 最小权限账户, TLS, NetworkPolicy |
| TB-05 | App ↔ External | Services → 支付/短信/邮件 | HTTPS, 签名验证, 密钥管理 |
| TB-06 | Admin ↔ Core | Admin → Services | OTP, RBAC, Audit Log |

---

## 7. 请求生命周期（以"用户下单支付"为例）

```
 1. Browser ──── HTTPS ────────────▶ CDN (加载 SPA 静态资源)
 2. Browser ──── HTTPS ────────────▶ Nginx → Kong (POST /api/v1/orders)
 3. Kong ────── JWT Verify ────────▶ User Service (验证身份)
 4. Kong ────── gRPC ──────────────▶ Order Service (创建订单)
 5. Order Svc ─ gRPC ──────────────▶ Product Service (锁定库存)
 6. Order Svc ─ gRPC ──────────────▶ Payment Service (发起支付)
 7. Payment Svc─ HTTPS ────────────▶ 支付宝/微信 (生成支付链接)
 8. Payment Svc◀ HTTPS Callback ─── 支付宝/微信 (支付结果回调, 验签)
 9. Payment Svc─ RabbitMQ ─────────▶ Order Service (支付成功事件)
10. Order Svc ── RabbitMQ ─────────▶ Notification Svc (发送通知)
11. Notification Svc ─ HTTPS ──────▶ 短信/邮件服务
12. Order Svc ── gRPC ─────────────▶ Product Service (扣减库存)
```

---

## 8. 技术栈总览

| 层级 | 技术 | 说明 |
|------|------|------|
| 前端 | React 18 + TypeScript + Vite | SPA + SSR (Next.js) |
| 反向代理 | Nginx + OpenResty + ModSecurity | SSL 终结、WAF、限流 |
| API 网关 | Kong Gateway | 路由、认证、熔断 |
| 后端框架 | Spring Boot 3 (Java 17) / Go 1.21 | 微服务，按业务域选择语言 |
| 服务通信 | REST (对外) / gRPC (对内) | API 网关 → REST；服务间 → gRPC |
| 消息队列 | RabbitMQ 3.x | 异步解耦、削峰填谷 |
| 数据库 | MySQL 8.0 InnoDB | 主库 + 只读副本 |
| 缓存 | Redis 7.0 Cluster | 会话、热点数据、限流 |
| 搜索 | Elasticsearch 8.x | 全文搜索 |
| 对象存储 | MinIO (S3-compatible) | 视频、图片 |
| 视频转码 | FFmpeg | 多码率 HLS 切片 |
| 容器编排 | Kubernetes (K8s) | 服务部署、扩缩容、自愈 |
| 服务治理 | Nacos | 注册发现、配置中心 |
| 监控 | Prometheus + Grafana | 指标采集、可视化告警 |
| 日志 | ELK (Elasticsearch + Logstash + Kibana) | 集中日志 |
| CI/CD | GitLab CI + ArgoCD | 持续集成与 GitOps 部署 |
| 密钥管理 | HashiCorp Vault | API Key、数据库密码、证书 |

---

## 9. 部署拓扑

```
                         Internet
                            │
              ┌─────────────┴─────────────┐
              │    CDN (阿里云 + 又拍云)     │
              └─────────────┬─────────────┘
                            │
    ╔═══════════════════════╧═══════════════════════╗
    ║                DMZ Subnet (10.0.0.0/24)       ║
    ║                                                ║
    ║  ┌─────────────────┐  ┌─────────────────┐     ║
    ║  │  Nginx-01       │  │  Nginx-02       │     ║
    ║  │  (Keepalived    │  │  (Keepalived    │     ║
    ║  │   VIP: .10)     │  │   standby)      │     ║
    ║  └────────┬────────┘  └────────┬────────┘     ║
    ╚═══════════╧════════════════════╧═══════════════╝
                │                    │
    ╔═══════════╧════════════════════╧═══════════════╗
    ║           App Subnet (10.0.1.0/24)             ║
    ║                                                ║
    ║  ┌──────────────────────────────────────────┐  ║
    ║  │        Kubernetes Cluster (3 Nodes)      │  ║
    ║  │                                          │  ║
    ║  │  ┌────────┐ ┌────────┐ ┌──────────────┐ │  ║
    ║  │  │ Kong   │ │ Kong   │ │ Kong (Ingress)│ │  ║
    ║  │  │ Pod-1  │ │ Pod-2  │ │ Controller    │ │  ║
    ║  │  └────────┘ └────────┘ └──────────────┘ │  ║
    ║  │  ┌────────────────────────────────────┐  │  ║
    ║  │  │  微服务 Pod 集群 (HPA 自动扩缩)     │  │  ║
    ║  │  │  User | Product | Order | Payment  │  │  ║
    ║  │  │  Merchant | Video | CS | Admin     │  │  ║
    ║  │  │  Notification | FFmpeg Worker      │  │  ║
    ║  │  └────────────────────────────────────┘  │  ║
    ║  └──────────────────────────────────────────┘  ║
    ╚═══════════╤════════════════════════════════════╝
                │
    ╔═══════════╧════════════════════════════════════╗
    ║          Data Subnet (10.0.2.0/24)             ║
    ║                                                ║
    ║  ┌──────────┐ ┌──────────┐ ┌──────────────┐   ║
    ║  │ MySQL    │ │ Redis    │ │ Elasticsearch│   ║
    ║  │ (3 节点) │ │ (6 节点) │ │ (3 节点)     │   ║
    ║  └──────────┘ └──────────┘ └──────────────┘   ║
    ║  ┌──────────┐ ┌──────────┐                    ║
    ║  │ MinIO    │ │ RabbitMQ │                    ║
    ║  │ (4 节点) │ │ (3 节点) │                    ║
    ║  └──────────┘ └──────────┘                    ║
    ╚════════════════════════════════════════════════╝
                │
    ╔═══════════╧════════════════════════════════════╗
    ║         Mgmt Subnet (10.0.3.0/24)              ║
    ║                                                ║
    ║  ┌──────────┐ ┌──────────┐ ┌──────────────┐   ║
    ║  │ Prometheus│ │ Grafana │ │ ELK Stack    │   ║
    ║  │ +Grafana │ │          │ │              │   ║
    ║  └──────────┘ └──────────┘ └──────────────┘   ║
    ║  ┌──────────┐ ┌──────────┐                    ║
    ║  │ Nacos    │ │ Vault    │                    ║
    ║  │ Cluster  │ │          │                    ║
    ║  └──────────┘ └──────────┘                    ║
    ╚════════════════════════════════════════════════╝
```

---

## 10. 网络策略摘要

| 源 (From) | 目标 (To) | 协议/端口 | 说明 |
|-----------|----------|-----------|------|
| Internet (0.0.0.0/0) | DMZ Nginx | TCP 443 | HTTPS 入口 |
| CDN 回源 IP | DMZ Nginx | TCP 443 | CDN 回源 |
| DMZ Nginx | App Kong | TCP 8000 | API 转发 |
| App Kong | 微服务 Pod | TCP 9090 (gRPC) | 服务间通信 |
| 微服务 Pod | Data MySQL | TCP 3306 | 数据库读写 |
| 微服务 Pod | Data Redis | TCP 6379 | 缓存读写 |
| 微服务 Pod | Data ES | TCP 9200 | 搜索 |
| 微服务 Pod | Data MinIO | TCP 9000 | 对象存储 |
| Payment Svc | 支付宝/微信 API | TCP 443 (出站) | 外部支付 |
| 支付宝/微信 | DMZ Nginx | TCP 443 (入站) | 支付回调 |
| Mgmt (VPN) | Data Subnet | TCP 3306/6379/9200 | 运维管理 |
| Mgmt (VPN) | Nacos | TCP 8848 | 服务治理控制台 |
| Mgmt (VPN) | Vault | TCP 8200 | 密钥管理 |

> 以上所有规则均由 Kubernetes NetworkPolicy + 云防火墙强制执行，默认拒绝所有未明确允许的流量。

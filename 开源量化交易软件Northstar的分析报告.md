# 开源量化交易软件Northstar的分析报告

> 分析版本：8.9.1
> 分析日期：2026-04-18

---

## 目录

1. [系统支持的功能](#1-系统支持的功能)
2. [对接的交易所](#2-对接的交易所)
3. [预训练模型的运行机制](#3-预训练模型的运行机制)
4. [自动化交易实现](#4-自动化交易实现)
5. [半自动交易](#5-半自动交易)
6. [风控手段](#6-风控手段)
7. [技术架构](#7-技术架构)
8. [代码架构与组织形式](#8-代码架构与组织形式)
9. [安全问题分析](#9-安全问题分析)

---

## 1. 系统支持的功能

### 1.1 核心功能模块

| 功能模块 | 说明 |
|---------|------|
| **网关管理** | 创建/修改/删除交易网关、连接/断开网关、模拟账户出入金 |
| **模组管理** | 创建/启用/停用交易模组、回测、模拟交易、运行时状态查询 |
| **交易管理** | 下单、撤单、交易计划（条件单）、成交记录查询 |
| **回测回放** | 历史数据回放、速度控制、步进播放、时间跳转 |
| **AI Copilot** | 多平台LLM对话、工具调用、向量存储 |
| **行情数据** | Tick/K线数据查询、实时推送 |
| **用户管理** | 用户认证和权限管理 |
| **策略探索器** | 策略开发调试工具 |
| **自定义指标** | 用户自定义技术指标 |

### 1.2 API控制器概览

系统通过以下REST控制器提供API：
- `GatewayController`：网关管理
- `ModuleController`：模组管理
- `TradeController`：交易操作
- `PlaybackController`：回测回放
- `CopilotChatController`：AI助手
- `MarketDataController`：行情数据
- `UserController`：用户管理

---

## 2. 对接的交易所

### 2.1 支持的渠道类型

系统通过 `ChannelType` 枚举定义以下交易渠道：

| 渠道类型 | 交易品种 | 行情支持 | 交易支持 | 说明 |
|---------|---------|---------|---------|------|
| **CTP** | 国内期货 | ✅ | ✅ | 上期技术综合交易平台，国内期货主流接入方式 |
| **CTP_SIM** | 国内期货模拟 | ✅ | ✅ | CTP模拟环境，仅管理员可用 |
| **TIGER** | 美股/港股/A股 | ✅ | ✅ | 老虎证券，支持股票交易 |
| **OKX** | 加密货币 | ✅ | ✅ | 欧易交易所，数字货币交易 |
| **BIAN** | 加密货币 | ✅ | ✅ | 币安交易所，数字货币交易 |
| **SIM** | 全品种模拟 | ✅ | ✅ | 本地模拟网关，用于策略测试 |
| **PLAYBACK** | 历史数据回放 | ✅ | ❌ | 回测专用，仅提供历史行情 |

### 2.2 网关架构

系统采用抽象网关设计：
- **MarketGateway**：行情网关接口，负责订阅和推送行情数据
- **TradeGateway**：交易网关接口，负责订单提交和成交回报

---

## 3. 预训练模型的运行机制

### 3.1 AI集成架构

Northstar提供两个层次的AI集成：

1. **TensorFlow模型集成**（策略层）
2. **AI Copilot**（助手层）

### 3.2 TensorFlow模型集成

#### 3.2.1 依赖版本
- TensorFlow Java: 0.5.0

#### 3.2.2 核心接口

系统定义了采样接口用于模型训练数据收集：

```java
public interface SamplingAware {
    SampleData sample();      // 执行采样
    boolean isSampling();      // 是否处于采样阶段
}
```

采样数据结构：
```java
public record SampleData(
    String actionDate,      // 样本日期
    String actionTime,      // 样本时间
    float[] states,         // 环境状态（特征向量）
    double marketPrice      // 市场价
) {}
```

#### 3.2.3 使用场景

- **强化学习训练**：通过采样接口收集市场状态数据
- **模型预测**：在策略中加载预训练模型进行决策
- **特征工程**：将市场数据转换为模型输入特征

### 3.3 AI Copilot系统

#### 3.3.1 支持的LLM平台

| 平台 | 标识 | 说明 |
|------|------|------|
| OpenAI | openai | GPT系列模型 |
| 智谱AI | zhipu | 清华系大模型 |
| DeepSeek | deepseek | 深度求索 |
| Moonshot | moonshot | 月之暗面 |
| 腾讯混元 | hunyuan | 腾讯大模型 |
| 零一万物 | lingyi | 零一万物 |
| Ollama | ollama | 本地部署模型 |
| MiniMax | minimax | MiniMax |
| 百川智能 | baichuan | 王小川团队 |

#### 3.3.2 核心能力

- **对话补全**：SSE流式对话
- **向量嵌入**：文本向量化
- **工具调用**：支持Function Calling
- **RAG支持**：集成Pinecone向量数据库

#### 3.3.3 内置工具

- 合约查询
- 天气查询
- 火车信息查询

---

## 4. 自动化交易实现

### 4.1 策略框架核心架构

#### 4.1.1 事件驱动模型

系统基于事件驱动模型设计，策略通过以下回调方法接收数据：

| 回调方法 | 触发时机 | 用途 |
|---------|---------|------|
| `onTick(Tick)` | 每笔行情Tick | 高频交易决策 |
| `onMergedBar(Bar)` | K线收盘 | 趋势跟踪策略 |
| `onOrder(Order)` | 订单状态变化 | 订单管理 |
| `onTrade(Trade)` | 成交回报 | 成交确认 |

#### 4.1.2 核心接口

- **TradeStrategy**：策略接口，所有策略必须实现
- **AbstractStrategy**：抽象基类，提供默认实现
- **IModuleContext**：模组上下文，策略与系统交互的核心

### 4.2 模组状态机

系统定义了完整的模组状态机：

| 状态 | 说明 |
|------|------|
| `EMPTY` | 空仓 |
| `HOLDING_LONG` | 持多仓 |
| `HOLDING_SHORT` | 持空仓 |
| `PLACING_ORDER` | 下单中 |
| `PENDING_ORDER` | 等待订单反馈 |

状态转换逻辑：
- 空仓 → 下单中 → 等待反馈 → 持仓
- 持仓 → 下单中 → 等待反馈 → 空仓

### 4.3 订单提交机制

#### 4.3.1 TradeIntent（交易意图）

自动处理撤单追单的高级订单机制，支持：

**操作类型**：
- 买开/卖开/买平/卖平
- 买反手/卖反手

**价格类型**：
- 市价/对手价/最新价/排队价/限价

**特性**：
- 超时自动撤单
- 自动追单

#### 4.3.2 TradeHelper（交易助手）

简化常用交易操作的辅助类：
- `doBuyOpen()`：对手价买开
- `doSellClose()`：对手价卖平
- `doBuyCloseAll()`：平掉所有多头持仓

### 4.4 指标框架

系统提供丰富的内置指标：

| 分类 | 包含指标 |
|------|---------|
| 动量指标 | RSI、KD |
| 趋势指标 | MA、EMA、MACD、PBX、瀑布线 |
| 波动率指标 | BOLL、TrueRange |
| 成交量指标 | VWAP、VolumeBoosting |
| 波浪指标 | 均线波浪 |
| 辅助指标 | 差值、最高值、最低值、标准化、求和、标准差 |

### 4.5 个性化交易逻辑支持

系统通过以下机制支持个性化交易逻辑：

1. **策略继承**：继承 `AbstractStrategy` 实现自定义逻辑
2. **动态参数**：`DynamicParams` + `@Setting` 注解定义可配置参数
3. **自定义指标**：继承 `AbstractIndicator` 实现专有指标
4. **多合约支持**：`initMultiContractHandler()` 处理多合约逻辑
5. **自定义指标显示**：`customIndicators()` 提供非标准指标可视化

---

## 5. 半自动交易

### 5.1 定义

半自动交易在Northstar中称为**"画线交易"**或**"交易计划"**，是一种条件单机制。用户预先设置入场价格、止损价格、止盈价格，系统在市场条件满足时自动执行交易。

### 5.2 核心实现

#### 5.2.1 数据结构

| 字段 | 说明 |
|------|------|
| `id` | 计划ID |
| `contractId` | 合约ID |
| `accountGatewayId` | 账户网关ID |
| `positionDir` | 持仓方向：long/short |
| `orderPrice` | 入场价格（null表示已有持仓） |
| `stopLossPrice` | 止损价格 |
| `takeProfitPrice` | 止盈价格 |
| `volume` | 交易数量 |
| `state` | 状态（STANDBY/RUNNING/COMPLETED） |

#### 5.2.2 执行逻辑

1. **条件入场**：设置入场价格，价格穿越时自动开仓
2. **持仓管理**：对已有持仓设置止损止盈
3. **价格穿越检测**：通过比较前后两笔Tick价格判断是否穿越条件价

### 5.3 使用场景

1. **条件入场**：设置入场价格，价格穿越时自动开仓
2. **持仓管理**：对已有持仓设置止损止盈
3. **完整交易计划**：同时设置入场价、止损价、止盈价

### 5.4 与自动化策略的区别

| 特性 | 半自动交易 | 自动化策略 |
|------|-----------|-----------|
| 触发方式 | 价格条件触发 | 事件驱动（Tick/K线） |
| 逻辑复杂度 | 简单（入场+止损+止盈） | 任意复杂 |
| 配置方式 | 界面手动配置 | 代码编写 |
| 状态管理 | 简单状态机 | 完整模组状态机 |
| 适用场景 | 单笔交易计划 | 持续运行的策略 |

---

## 6. 风控手段

### 6.1 订单过滤器

#### 6.1.1 核心接口

```java
public interface OrderRequestFilter {
    void doFilter(SubmitOrderReq orderReq);
}
```

#### 6.1.2 默认过滤器实现

`DefaultOrderFilter` 提供以下风控：

| 风控规则 | 说明 |
|---------|------|
| **日内发单限制** | 单合约每日最多4000笔委托（CTP免申报费上限） |
| **合约范围限制** | 只能交易模组绑定的合约 |
| **自动停用** | 触发风控时自动停用模组 |

### 6.2 账户级风控

#### 6.2.1 资金锁定机制

`TradeAccount` 提供资金预锁定功能：
- 下单前检查可用资金
- 执行资金锁定
- 订单完成后解锁

#### 6.2.2 风险度计算

```
风险度 = 1 - 可用资金 / 账户权益
```

### 6.3 模组级风控

#### 6.3.1 状态机保护

模组状态机确保交易操作的合法性：
- 空仓状态下只能开仓
- 持仓状态下只能平仓或反手
- 下单中状态拒绝新订单

### 6.4 风控汇总

| 风控类型 | 实现位置 | 功能说明 |
|---------|---------|---------|
| **日内发单限制** | DefaultOrderFilter | 单合约每日最多4000笔委托 |
| **合约范围限制** | DefaultOrderFilter | 只能交易模组绑定的合约 |
| **资金预锁定** | TradeAccount | 下单前检查并锁定资金 |
| **风险度计算** | TradeAccount | 实时计算账户风险度 |
| **状态机保护** | ModuleState | 防止非法状态转换 |
| **自动停用** | DefaultOrderFilter | 触发风控时自动停用模组 |

---

## 7. 技术架构

### 7.1 技术栈总览

#### 7.1.1 核心框架

| 技术 | 版本 | 用途 |
|------|------|------|
| Java | 21 | 编程语言（虚拟线程支持） |
| Spring Boot | 3.3.5 | 应用框架 |
| Spring Data JPA | - | 数据持久化 |
| Spring Web | - | REST API层 |
| Spring Retry | 2.0.5 | 重试机制 |

#### 7.1.2 数据与消息

| 技术 | 版本 | 用途 |
|------|------|------|
| H2 Database | 2.2.224 | 嵌入式数据库 |
| Protocol Buffers | 4.28.3 | 数据序列化 |
| Disruptor | 3.4.4 | 高性能事件处理 |
| Netty-SocketIO | 2.0.11 | 实时WebSocket通信 |

#### 7.1.3 工具库

| 技术 | 版本 | 用途 |
|------|------|------|
| Lombok | 1.18.42 | 减少样板代码 |
| Fastjson2 | 2.0.56 | JSON处理 |
| Guava | 33.0.0-jre | Google核心库 |
| Apache Commons Lang3 | 3.17.0 | 工具函数 |
| Apache Commons Math3 | 3.6.1 | 数学计算 |
| Hutool | 5.7.22 | 国产工具库（加密） |
| Jackson | 2.16.1 | JSON/XML处理 |

#### 7.1.4 AI/ML

| 技术 | 版本 | 用途 |
|------|------|------|
| TensorFlow Java | 0.5.0 | 机器学习集成 |
| OkHttp3 | 4.12.0 | HTTP客户端（LLM API） |
| jtokkit | 1.1.0 | Token管理 |

### 7.2 中间件与通信协议

#### 7.2.1 事件引擎

系统使用 **LMAX Disruptor** 作为核心事件引擎：

- **RingBuffer大小**：65536
- **多生产者/多消费者**模型
- **支持多种等待策略**：
  - BlockingWaitStrategy：阻塞等待（CPU友好）
  - BusySpinWaitStrategy：自旋等待（低延迟）
  - SleepingWaitStrategy：睡眠等待（平衡）
  - YieldingWaitStrategy：让出CPU（高吞吐量）

#### 7.2.2 通信协议

| 协议 | 用途 | 实现 |
|------|------|------|
| **REST/HTTP** | API接口 | Spring Web |
| **SSE** | 实时数据推送 | Spring SseEmitter |
| **WebSocket/SocketIO** | 实时通信 | Netty-SocketIO |
| **Protobuf** | 数据序列化 | Google Protocol Buffers |

### 7.3 高频交易性能优化

#### 7.3.1 架构层面

1. **无锁队列**：Disruptor RingBuffer 实现无锁并发
2. **事件驱动**：单线程事件处理，避免锁竞争
3. **批量处理**：Disruptor 支持批量事件消费

#### 7.3.2 运行时层面

1. **虚拟线程**：Spring Boot 3.2+ 启用虚拟线程
2. **响应压缩**：大响应启用Gzip压缩

#### 7.3.3 数据层面

1. **协议缓冲**：Protobuf 高效序列化
2. **对象池化**：减少GC压力
3. **缓存**：EHCache 3.10.8 缓存热点数据

### 7.4 系统架构

```
前端层 (Vue3)
    │ REST/SSE/WebSocket
    ▼
API网关层 (Spring Web)
    │ Controller + 安全拦截器
    ▼
服务层 (Spring Service)
    │
    ▼
事件引擎层 (Disruptor)
    │ RingBuffer (65536)
    ▼
模组层 / 账户层 / 网关层
    │
    ▼
外部系统（交易所/券商API）
```

---

## 8. 代码架构与组织形式

### 8.1 模块结构

Northstar采用多模块Maven项目结构：

```
northstar-pro/
├── pom.xml                          # 父POM，版本管理
│
├── northstar-api/                   # API模块（核心接口和数据模型）
│   ├── ai/                          # AI相关接口
│   ├── common/                      # 通用组件（常量、事件、异常、模型、工具）
│   ├── data/                        # 数据访问接口
│   ├── datasource/                  # 数据源接口
│   ├── gateway/                     # 网关接口
│   ├── indicator/                   # 指标框架
│   ├── meta/                        # 元数据
│   └── strategy/                    # 策略框架
│
├── northstar-main/                  # 主应用模块
│   ├── app/                         # 应用层（控制器、服务、认证、安全）
│   ├── account/                     # 账户管理
│   ├── config/                      # 配置类
│   ├── data/                        # 数据访问实现
│   ├── event/                       # 事件处理
│   ├── module/                      # 模组实现
│   └── trader/                      # 交易实现
│
├── northstar-gateway-sim/           # 模拟网关模块
├── northstar-gateway-playback/      # 回放网关模块（回测）
├── northstar-strategy-example/      # 策略示例模块
├── northstar-copilot/               # AI助手模块
└── northstar-monitor-next/          # 前端项目（Vue3 + Vite）
```

### 8.2 核心设计模式

#### 8.2.1 策略框架模式

- **TradeStrategy** 接口定义策略契约
- **AbstractStrategy** 提供默认实现
- 用户策略继承 AbstractStrategy 实现自定义逻辑

#### 8.2.2 网关工厂模式

- **GatewayFactory** 接口定义网关创建契约
- **GatewayMetaProvider** 管理所有可用网关工厂
- 运行时根据 ChannelType 创建对应网关实例

#### 8.2.3 事件处理模式

- **FastEventEngine** 接口定义事件引擎契约
- **DisruptorFastEventEngine** 基于LMAX Disruptor实现
- **AbstractEventHandler** 定义事件处理器基类

### 8.3 代码规范

| 规范项 | 说明 |
|--------|------|
| 接口命名 | `I` 前缀或无前缀 |
| 抽象类命名 | `Abstract` 前缀 |
| 依赖注入 | 优先使用构造器注入 |
| 日志 | SLF4J + Logback |
| 异常处理 | 全局异常处理器 + 自定义异常 |

---

## 9. 安全问题分析

### 9.1 已实施的安全措施

#### 9.1.1 CSRF防护

`AuthCheckerInterceptor` 实现CSRF Token验证：
- 拦截路径：`/northstar/**`
- 排除路径：`/northstar/user/**`、`/northstar/reset`
- 验证机制：Session中的CSRF Token与请求头对比

#### 9.1.2 Session安全

```yaml
server:
  servlet:
    session:
      cookie:
        same-site: strict    # 防止CSRF
        secure: true          # 仅HTTPS传输
```

#### 9.1.3 SSL/TLS

- 密钥库类型：JKS
- 支持协议：TLSv1.2、TLSv1.3

#### 9.1.4 恶意请求过滤

`MaliciousIPCollector` 实现IP限流：
- 最大可疑请求数：10次/天
- 超过阈值自动阻止

#### 9.1.5 认证机制

- 基于 JWT 的认证（`java-jwt:4.4.0`）
- 使用 Hutool crypto 进行密码加密

### 9.2 潜在安全问题

#### 9.2.1 敏感信息硬编码 🔴 高风险

**问题**：`application.yml` 中硬编码密钥库密码

```yaml
server:
  ssl:
    key-store-password: s20ku0o017  # 硬编码密码！
```

**风险**：
- 密码提交到版本控制系统
- 任何可以访问代码库的人都能获取密码

**建议**：
- 使用环境变量或配置中心
- 使用 `jasypt` 等加密工具加密敏感配置

#### 9.2.2 H2 Console 安全风险 🔴 高风险

**问题**：H2 Console默认启用

```yaml
spring:
  h2:
    console:
      enabled: true        # 生产环境应禁用
      path: /h2-console
```

**风险**：
- 攻击者可访问数据库管理界面
- 若使用弱密码或无密码，可直接访问数据

**建议**：
- 生产环境禁用 H2 Console
- 或添加IP白名单和强认证

#### 9.2.3 CORS配置过于宽松 🟡 中风险

**问题**：允许所有来源

```java
config.addAllowedOriginPattern("*");      // 允许所有来源！
config.setAllowCredentials(true);
```

**风险**：
- 任意网站都可以发起跨域请求
- 配合其他漏洞可能造成数据泄露

**建议**：
- 生产环境配置具体的允许域名
- 不要使用 `*` 通配符

#### 9.2.4 第三方依赖安全 🟡 中风险

| 依赖 | 当前版本 | 风险评估 |
|------|---------|---------|
| fastjson2 | 2.0.56 | ⚠️ 历史存在高危反序列化漏洞 |
| hutool | 5.7.22 | ⚠️ 版本较旧（2021年发布） |
| H2 Database | 2.2.224 | ⚠️ 需检查已知CVE |

**建议**：
- 升级到最新安全版本
- 定期检查依赖漏洞

#### 9.2.5 SQL注入风险 🟢 低风险

**现状**：
- 使用 Spring Data JPA + Hibernate
- JPA方法命名查询自动参数化

**潜在风险**：
- `@Query` 注解拼接字符串可能存在风险
- 原生SQL查询（`nativeQuery = true`）需要检查

**建议**：
- 审计所有 `@Query` 注解的使用
- 禁止字符串拼接SQL
- 使用参数绑定或命名参数

#### 9.2.6 XSS风险 🟢 低风险

**现状**：
- 前端使用Vue3框架，默认HTML转义

**潜在风险**：
- 使用 `v-html` 指令
- 动态渲染用户输入
- JSON数据中包含恶意脚本

**建议**：
- 前端避免使用 `v-html`
- 对用户输入进行HTML转义
- API返回数据进行严格类型校验

#### 9.2.7 日志敏感信息泄露 🟢 低风险

**潜在风险**：
- 订单信息、账户信息可能被记录
- API密钥、Token可能出现在调试日志中

**建议**：
- 审计日志输出内容
- 敏感信息脱敏处理
- 生产环境关闭DEBUG级别日志

### 9.3 安全建议汇总

| 优先级 | 问题 | 建议措施 |
|--------|------|---------|
| 🔴 高 | 硬编码密钥密码 | 使用环境变量或加密配置 |
| 🔴 高 | H2 Console启用 | 生产环境禁用或加强认证 |
| 🟡 中 | CORS允许所有来源 | 配置具体允许域名 |
| 🟡 中 | 第三方依赖版本 | 定期检查并升级安全版本 |
| 🟡 中 | fastjson2版本 | 升级到最新安全版本 |
| 🟢 低 | 日志敏感信息 | 敏感数据脱敏处理 |
| 🟢 低 | SQL注入风险 | 审计原生SQL使用 |
| 🟢 低 | XSS风险 | 前端输入验证和转义 |

### 9.4 安全架构评分

| 安全维度 | 评分 | 说明 |
|---------|------|------|
| 认证授权 | ⭐⭐⭐ | JWT认证 + Session管理 |
| CSRF防护 | ⭐⭐⭐⭐ | CSRF Token验证 |
| XSS防护 | ⭐⭐⭐ | Vue默认防护，需检查v-html |
| SQL注入防护 | ⭐⭐⭐⭐ | JPA参数化查询 |
| 传输安全 | ⭐⭐⭐⭐ | SSL/TLS + Secure Cookie |
| 配置安全 | ⭐⭐ | 存在硬编码密码问题 |
| 依赖安全 | ⭐⭐⭐ | 部分依赖需升级 |
| 监控防护 | ⭐⭐⭐ | 恶意IP过滤 |

**综合评分**：⭐⭐⭐ (3/5)

系统具备基本的安全防护机制，但在配置管理和依赖维护方面存在改进空间。

---

*报告生成时间：2026-04-18*

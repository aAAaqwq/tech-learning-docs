# Temporal 0→1 本质理解

> 调研日期: 2026-02-26
> 调研人员: 小research (@daniel_research_bot)

---

## 一句话定义

**Temporal = 让代码"永不失败"的分布式工作流引擎**

你的代码崩溃了？网络断了？服务器挂了？Temporal 保证你的任务**从中断点继续执行**，无论是几秒还是几年。

---

## 核心原理（类比理解）

```
传统代码执行：
┌─────────────────────────────────────┐
│ A → B → C → 💥崩溃 → 全部重来/丢失 │
└─────────────────────────────────────┘

Temporal执行：
┌─────────────────────────────────────┐
│ A → B → C → 💥崩溃 → 重启 → C继续→D│
└─────────────────────────────────────┘
         ↑
    事件历史记录（Event History）
```

**核心机制**：
- 每一步操作都记录到 **Event History**
- 崩溃后通过 **Replay（重放）** 恢复状态
- Workflow代码必须是**确定性的**（同样输入=同样输出）

---

## 三大核心概念

| 概念 | 是什么 | 类比 |
|------|-------|------|
| **Workflow** | 业务逻辑编排 | 导演剧本 |
| **Activity** | 具体操作（可失败） | 演员动作 |
| **Worker** | 执行代码的进程 | 演员本人 |

### 代码示例

```python
from temporalio import workflow

# Workflow = 编排逻辑
@workflow.defn
class OrderWorkflow:
    @workflow.run
    async def run(self, order_id: str) -> str:
        # 调用Activity（具体操作）
        payment = await workflow.execute_activity(
            process_payment, 
            order_id,
            start_to_close_timeout=timedelta(seconds=60)
        )
        
        inventory = await workflow.execute_activity(
            check_inventory, 
            order_id,
            start_to_close_timeout=timedelta(seconds=30)
        )
        
        return await workflow.execute_activity(
            ship_order, 
            order_id,
            start_to_close_timeout=timedelta(seconds=120)
        )
```

```python
from temporalio import activity

# Activity = 具体操作
@activity.defn
async def process_payment(order_id: str) -> dict:
    # 调用支付API
    result = await payment_api.charge(order_id)
    return {"status": "success", "transaction_id": result.id}

@activity.defn
async def check_inventory(order_id: str) -> bool:
    # 检查库存
    return await inventory_service.check(order_id)

@activity.defn
async def ship_order(order_id: str) -> str:
    # 发货
    tracking = await shipping_service.create(order_id)
    return tracking.tracking_number
```

---

## 为什么企业需要它？

| 场景 | 没有Temporal | 有Temporal |
|------|-------------|-----------|
| 支付处理 | 支付成功但发货失败→钱货两失 | 自动重试/回滚 |
| 订单履约 | 复杂状态机容易出bug | 状态自动持久化 |
| 定时任务 | cron任务崩溃后丢失 | 永不丢失，精确一次 |
| 微服务编排 | 分布式事务难处理 | 简化为顺序代码 |
| AI Agent | 长时间任务容易中断 | 可靠执行数天/数周 |

### 企业案例

- **Snap**: "Temporal是最好的工作流抽象"
- **Replit**: 编码Agent大规模可靠执行
- **Nvidia**: AI基础设施
- **Alaska Airlines**: 航班调度系统

---

## 架构详解

```
┌──────────────────────────────────────────────────┐
│                  Temporal Server                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │  History   │  │  Matching  │  │  Frontend  │ │
│  │  Service   │  │  Service   │  │  Service   │ │
│  └────────────┘  └────────────┘  └────────────┘ │
│                                                  │
│  ┌─────────────────────────────────────────────┐│
│  │         Persistence Layer                   ││
│  │    (PostgreSQL / MySQL / Cassandra)         ││
│  └─────────────────────────────────────────────┘│
└──────────────────────────────────────────────────┘
         ↑                    ↑
         │ gRPC               │ gRPC
         ↓                    ↓
┌─────────────────┐  ┌─────────────────┐
│   Worker Pool   │  │   Worker Pool   │
│  ┌───────────┐  │  │  ┌───────────┐  │
│  │ Workflow  │  │  │  │ Activity  │  │
│  │  Worker   │  │  │  │  Worker   │  │
│  └───────────┘  │  │  └───────────┘  │
└─────────────────┘  └─────────────────┘
```

### 组件说明

| 组件 | 职责 |
|------|------|
| **Temporal Server** | 存储+调度+超时管理 |
| **History Service** | 管理Workflow Event History |
| **Matching Service** | 任务分发到Worker |
| **Frontend Service** | API入口 |
| **Worker** | 执行用户代码（可部署在任何地方） |

---

## 企业部署选择

### Temporal Cloud（推荐生产环境）

| 特点 | 说明 |
|------|------|
| 成本 | 按Workflow执行次数计费 |
| SLA | 99.9% 可用性保障 |
| 运维 | 零运维，自动扩展 |
| 安全 | SOC2合规，加密存储 |

### 自托管（Self-hosted）

**适用场景**：
- 数据敏感，需要完全控制
- 成本敏感，大规模使用
- 合规要求，数据不出境

**部署组件**：
```yaml
# docker-compose.yml 示例
services:
  temporal:
    image: temporalio/auto-setup:latest
    ports:
      - "7233:7233"
    environment:
      - DB=postgresql
      - DB_PORT=5432
    depends_on:
      - postgresql
  
  postgresql:
    image: postgres:13
    environment:
      - POSTGRES_USER=temporal
      - POSTGRES_PASSWORD=temporal
```

---

## 快速上手路径

### Day 1: 本地体验
```bash
# 安装CLI
brew install temporal

# 启动本地服务器
temporal server start-dev

# 查看UI
open http://localhost:8233
```

### Day 2-3: 写第一个Workflow
```bash
# Python SDK
pip install temporalio

# 创建项目
temporal project init my-first-workflow
```

### Week 1: 集成业务
- 替换现有的定时任务
- 重构复杂的异步流程
- 添加监控和告警

### Week 2+: 生产部署
- Kubernetes部署Worker
- PostgreSQL集群配置
- 监控集成（Prometheus/Grafana）

---

## 关键设计原则

### 1. Workflow确定性 ⚠️

**不能做的事**：
```python
# ❌ 错误 - 非确定性
@workflow.defn
class BadWorkflow:
    def run(self):
        time_now = datetime.now()  # 每次重放结果不同！
        random_num = random.random()  # 每次重放结果不同！
        global_counter += 1  # 全局状态！
```

**正确的做法**：
```python
# ✅ 正确 - 确定性
@workflow.defn
class GoodWorkflow:
    def run(self):
        time_now = workflow.now()  # 使用Temporal提供的时间
        random_num = workflow.random()  # 使用Temporal提供的随机
        # 状态存储在Workflow中
```

### 2. Activity幂等性 🔄

Activity可能被多次调用，必须幂等：
```python
@activity.defn
async def charge_credit_card(order_id: str, amount: float) -> dict:
    # 先检查是否已处理
    existing = await db.get_transaction(order_id)
    if existing:
        return existing  # 直接返回，不重复扣款
    
    # 处理支付
    result = await payment_api.charge(order_id, amount)
    
    # 记录处理结果
    await db.save_transaction(order_id, result)
    return result
```

### 3. 长时间运行 ⏰

Workflow可以运行数年：
```python
@workflow.defn
class SubscriptionWorkflow:
    def run(self, user_id: str):
        while True:
            # 每月扣款
            await workflow.execute_activity(
                monthly_charge, user_id
            )
            # 等待一个月
            await workflow.sleep(timedelta(days=30))
```

### 4. 版本兼容 📦

代码升级时Event History要能重放：
```python
@workflow.defn
class OrderWorkflow:
    def run(self, order_id: str):
        # 使用patch进行版本控制
        if workflow.patched("v2-feature"):
            # 新逻辑
            return self.run_v2(order_id)
        else:
            # 旧逻辑（兼容正在运行的Workflow）
            return self.run_v1(order_id)
```

---

## 常见使用场景

### 1. 订单处理
```
下单 → 支付 → 库存检查 → 发货 → 通知
```

### 2. 用户注册
```
创建账号 → 发送验证邮件 → 等待验证 → 初始化数据
```

### 3. 数据处理Pipeline
```
数据采集 → 清洗 → 转换 → 存储 → 通知
```

### 4. AI Agent执行
```
接收任务 → 规划 → 执行 → 验证 → 返回结果
```

---

## SDK支持

| 语言 | SDK | 状态 |
|------|-----|------|
| Go | `go.temporal.io/sdk` | ✅ 官方 |
| Java | `io.temporal:temporal-sdk` | ✅ 官方 |
| Python | `temporalio` | ✅ 官方 |
| TypeScript | `@temporalio/*` | ✅ 官方 |
| .NET | `Temporalio` | ✅ 社区 |

---

## 官方资源

- 📖 文档: https://docs.temporal.io
- 💻 GitHub: https://github.com/temporalio/temporal
- 🎓 学习: https://learn.temporal.io
- 💬 社区: https://temporal.io/slack
- 📝 博客: https://temporal.io/blog

---

## 总结

**Temporal适合你，如果**：
- ✅ 有长时间运行的复杂业务流程
- ✅ 需要可靠执行，不能容忍数据丢失
- ✅ 微服务编排，分布式事务
- ✅ AI Agent需要可靠执行

**可能不适合，如果**：
- ❌ 简单的CRUD应用
- ❌ 对延迟极其敏感（毫秒级）
- ❌ 团队不愿意学习新概念

---

*调研人: 小research*
*座右铭: 没有来源的结论都是耍流氓*

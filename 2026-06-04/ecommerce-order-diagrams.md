# 电商下单支付场景技术图表

## 场景描述

```text
用户浏览商品 -> 加入购物车 -> 提交订单 -> 锁库存 -> 发起支付 -> 支付成功 -> 扣库存 -> 通知商家发货
```

## 1. 业务流程图

```mermaid
flowchart TD
    A["用户浏览商品"] --> B["加入购物车"]
    B --> C["提交订单"]
    C --> D{"库存是否充足？"}
    D -- "否" --> E["提示库存不足"]
    D -- "是" --> F["创建订单"]
    F --> G["锁定库存"]
    G --> H["发起支付"]
    H --> I{"支付是否成功？"}
    I -- "否" --> J["订单待支付 / 支付失败"]
    I -- "是" --> K["支付成功"]
    K --> L["扣减库存"]
    L --> M["通知商家发货"]
    M --> N["订单进入待发货状态"]
```

## 2. 系统架构图

```mermaid
flowchart LR
    subgraph Client["客户端"]
        App["App / H5 / 小程序"]
    end

    subgraph Gateway["接入层"]
        API["API Gateway"]
    end

    subgraph Services["业务服务层"]
        UserSvc["用户服务"]
        ProductSvc["商品服务"]
        CartSvc["购物车服务"]
        OrderSvc["订单服务"]
        StockSvc["库存服务"]
        PaySvc["支付服务"]
        NotifySvc["通知服务"]
    end

    subgraph Infra["基础设施"]
        DB[("MySQL")]
        Redis[("Redis")]
        MQ["消息队列"]
    end

    App --> API
    API --> UserSvc
    API --> ProductSvc
    API --> CartSvc
    API --> OrderSvc

    OrderSvc --> StockSvc
    OrderSvc --> PaySvc
    PaySvc --> MQ
    MQ --> NotifySvc

    UserSvc --> DB
    ProductSvc --> DB
    CartSvc --> Redis
    OrderSvc --> DB
    StockSvc --> DB
    StockSvc --> Redis
    PaySvc --> DB
```

## 3. 时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as 客户端
    participant O as 订单服务
    participant S as 库存服务
    participant P as 支付服务
    participant M as 消息队列
    participant N as 通知服务

    U->>C: 点击提交订单
    C->>O: 创建订单请求
    O->>S: 校验并锁定库存
    S-->>O: 库存锁定成功
    O-->>C: 返回待支付订单
    C->>P: 发起支付
    P-->>C: 返回支付页面 / 支付参数
    U->>P: 完成支付
    P->>O: 支付结果回调
    O->>S: 确认扣减库存
    S-->>O: 扣减成功
    O->>M: 发送订单支付成功消息
    M->>N: 投递通知任务
    N->>U: 发送支付成功通知
```

## 4. 数据模型 ER 图

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : included_in
    ORDER ||--o{ PAYMENT : paid_by
    ORDER ||--o| REFUND : may_have
    ORDER ||--o{ ORDER_STATUS_LOG : records

    USER {
        string id
        string name
        string phone
    }

    PRODUCT {
        string id
        string name
        decimal price
        int stock
    }

    ORDER {
        string id
        string user_id
        decimal total_amount
        string status
        datetime created_at
    }

    ORDER_ITEM {
        string id
        string order_id
        string product_id
        int quantity
        decimal price
    }

    PAYMENT {
        string id
        string order_id
        string pay_channel
        decimal amount
        string status
    }

    REFUND {
        string id
        string order_id
        decimal amount
        string status
    }

    ORDER_STATUS_LOG {
        string id
        string order_id
        string from_status
        string to_status
        datetime created_at
    }
```

## 5. 订单状态机图

```mermaid
stateDiagram-v2
    [*] --> PendingPay: 创建订单

    PendingPay --> Paid: 支付成功
    PendingPay --> Canceled: 超时未支付
    PendingPay --> Canceled: 用户取消

    Paid --> PendingShip: 库存扣减成功
    PendingShip --> Shipped: 商家发货
    Shipped --> Finished: 用户确认收货
    Shipped --> Finished: 自动确认收货

    Paid --> Refunding: 用户申请退款
    PendingShip --> Refunding: 用户申请退款
    Refunding --> Refunded: 退款成功
    Refunding --> Paid: 退款失败

    Canceled --> [*]
    Finished --> [*]
    Refunded --> [*]
```

## 6. 数据流图

```mermaid
flowchart LR
    A["用户行为数据"] --> B["客户端埋点"]
    B --> C["日志采集服务"]
    C --> D["实时消息队列"]
    D --> E["实时计算"]
    D --> F["离线数仓"]

    E --> G["实时大盘"]
    E --> H["风控规则"]
    F --> I["订单分析报表"]
    F --> J["用户画像"]

    O["订单服务"] --> D
    P["支付服务"] --> D
    S["库存服务"] --> D
```

## 7. 异常补偿流程图

```mermaid
flowchart TD
    A["支付成功回调"] --> B["更新订单状态"]
    B --> C{"订单状态更新成功？"}

    C -- "是" --> D["扣减库存"]
    C -- "否" --> E["记录失败日志"]
    E --> F["进入重试队列"]
    F --> B

    D --> G{"库存扣减成功？"}
    G -- "是" --> H["发送支付成功消息"]
    G -- "否" --> I["触发库存补偿"]
    I --> J["人工告警 / 自动退款"]

    H --> K{"消息发送成功？"}
    K -- "是" --> L["流程结束"]
    K -- "否" --> M["消息重试"]
    M --> H
```

## 常用组合

日常写技术方案时，这个场景一般最有价值的是：

```text
业务流程图
系统架构图
时序图
数据模型 ER 图
状态机图
```

如果方案涉及稳定性、数据分析、支付一致性，再补：

```text
异常补偿流程图
数据流图
部署架构图
```

# Mermaid 图表模式库

## 系统上下文图 (地盘图)

```mermaid
graph TB
    User[用户] --> Gateway[API Gateway]
    Gateway --> UserService[用户服务]
    Gateway --> OrderService[订单服务]
    OrderService --> DB[(数据库)]
    OrderService --> Cache[(缓存)]
    OrderService --> PaymentService[支付服务]
    PaymentService --> PaymentProvider[第三方支付]
```

## 序列图 (侧样图)

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant S as Service
    participant DB as Database
    
    C->>G: POST /orders
    G->>G: Auth check
    G->>S: createOrder(items)
    S->>DB: BEGIN
    S->>DB: INSERT order
    S->>DB: INSERT items
    S->>DB: COMMIT
    S-->>G: { orderId, status }
    G-->>C: 201 Created
```

## 组件图 (平面图)

```mermaid
graph LR
    subgraph Frontend
        Pages[Pages]
        Components[Components]
        Store[State Store]
    end
    
    subgraph Backend
        API[API Layer]
        Logic[Business Logic]
        Repo[Repository]
    end
    
    subgraph Data
        PG[(PostgreSQL)]
        Redis[(Redis)]
    end
    
    Pages --> Components
    Pages --> Store
    Components --> API
    API --> Logic
    Logic --> Repo
    Repo --> PG
    Logic --> Redis
```

## 状态图 (行为图)

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Reviewing: submit
    Reviewing --> Approved: approve
    Reviewing --> Rejected: reject
    Rejected --> Draft: revise
    Approved --> Deployed: deploy
    Deployed --> [*]
```

## ER 图 (数据关系图)

```mermaid
erDiagram
    USER ||--o{ ORDER : creates
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER_ITEM }o--|| PRODUCT : references
    USER {
        uuid id PK
        string email
        string name
    }
    ORDER {
        uuid id PK
        uuid user_id FK
        string status
        decimal total
    }
    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity
    }
    PRODUCT {
        uuid id PK
        string name
        decimal price
    }
```



```
① 业务采集与加工
   字节 CI/CD 流水线引擎（类比gitlab ci） (状态变更：触发/结束/首次成功等)
        │  Push (RPC / Webhook / 原始事件)
        ▼
   指标加工服务 (这里是psm，一个跑在tce的服务)
   └─ 清洗补齐：计算 duration/first_success_duration、关联 MR/分支/部门等字段

        │  ② 事件总线 SDK 发送 JSON 事件（这里事件总线是一种云服务，可以理解为在mq上又封装一层，是数据的消费者，也是mq的生产者）
        ▼
   EventBus (事件: 事件名称，代理: xxx.xxx.proxy)(这里的proxy分为控制面和数据面，控制面来配置一切相关内容。而数据面是无状态网关集群，它连接着后端mq集群的长链接池)
   └─ 权限校验、事件治理、路由转发

        │  ③ 作为生产者写入底层 MQ
        ▼
   MQ (集群: 集群名称，Topic: 名称，10 分区，TTL 48h)
   └─ 削峰填谷、消息持久化缓冲

        ├──────────────────────────────┐
        │ ④ 实时消费入仓                │ ④ 离线同步入仓
        ▼                              ▼
   ClickHouse 消费组               Dorado 消费组
   (CONSUMER_dwm_pipeline_local)   (dorado_dwm_pipeline2hive)
        │                              │
        ▼                              ▼
   ClickHouse 表                   Hive 表 (HDFS 文件 + Metastore 元数据)

        └──────────────┬───────────────┘
                       │ ⑤ 风神「直连」下发 SQL 查询
                       ▼
   Aeolus 数据集: dwm_pipeline
   └─ 封装维度与指标(成功率/失败率/P75/P90/P95耗时等) → 渲染为仪表盘/图表展示
```


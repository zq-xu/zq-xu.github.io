---
description: 用 Golang 连接并使用本地 Kafka：sarama 连接与配置、同步与异步生产、按分区直读、消费组与位点提交、Topic 管理、消费组与堆积查询、端到端一键回归，配套可运行的 cobra 示例项目。
date: 2026-11-12
recommend: 4
tag:
 - Kafka
tags:
 - Kafka
 - Golang
 - Sarama
categories:
 - Open Source
---

# Golang 客户端连接与使用

用 Golang 连接本地 Kafka，把常用功能逐个用起来：连接与配置、生产消息、按分区直接消费、消费组与位点提交、Topic 管理、堆积查询，最后一条命令做端到端回归。

配套的可运行项目在仓库 [`docs/public/demos/kafka`](https://github.com/zq-xu/zq-xu.github.io/tree/master/docs/public/demos/kafka)：每个能力对应一个子命令（基于 [sarama](https://github.com/IBM/sarama) 与 [cobra](https://github.com/spf13/cobra)），也对应一个 `make` 目标，可独立运行、独立观察结果。完整代码看项目，正文只放理解用法所需的短片段。

默认本地已按 [Kafka 本地部署与运行](./local-deployment.md) 起好集群（`make kafka-up` 之后 `healthy`），下文命令都在 `docs/public/demos/kafka` 目录执行。

## 准备

| 项 | 要求 |
|---|---|
| Kafka | 已按 [Kafka 本地部署与运行](./local-deployment.md) 起好，`make kafka-status` 显示 `healthy` |
| Go | 1.27.4（项目 `go.mod` 声明的版本） |
| 依赖 | `github.com/IBM/sarama v1.60.2`、`github.com/spf13/cobra v1.10.2` |

Go 未安装时，macOS 使用 Homebrew：

```bash
brew install go
go version
```

Linux 下载官方二进制包（版本与上表一致）：

```bash
GO_VERSION=1.27.4
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
curl -Lo go.tgz "https://go.dev/dl/go${GO_VERSION}.linux-${ARCH}.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go.tgz
export PATH="/usr/local/go/bin:${PATH}"
go version
```

`PATH` 修改需要写入 `~/.bashrc` 或 `~/.zshrc` 才能在新终端生效。拉取依赖并编译，预期无输出即成功：

```bash
git clone https://github.com/zq-xu/zq-xu.github.io.git
cd zq-xu.github.io/docs/public/demos/kafka

go mod download
go build ./...
```

## 连接与配置

连接只有两个入口：broker 地址与一份 `sarama.Config`。本地集群的地址是 `localhost:9092`（即 `KAFKA_ADVERTISED_LISTENERS`）；配置里有四项默认就该打开的可靠性设置：

```go
cfg := sarama.NewConfig()
cfg.Version = sarama.V3_9_0_0                 // align with the broker version
cfg.Producer.RequiredAcks = sarama.WaitForAll // leader + all in-sync replicas
cfg.Producer.Idempotent = true                // dedupe retries by producer id + sequence
cfg.Net.MaxOpenRequests = 1                   // hard requirement of the idempotent producer
cfg.Consumer.Offsets.Initial = sarama.OffsetOldest
```

完整模板在 [`internal/kafkax/config.go`](https://github.com/zq-xu/zq-xu.github.io/blob/master/docs/public/demos/kafka/internal/kafkax/config.go)，四项取值的含义：

| 配置 | 取值 | 为什么 |
|---|---|---|
| `Version` | `V3_9_0_0` | 对齐 broker 3.9.1；版本偏低会静默降级协议 |
| `RequiredAcks` | `WaitForAll` | 等 ISR（同步副本）全部落盘才返回，单副本宕机不丢消息 |
| `Idempotent` | `true`（配 `MaxOpenRequests=1`） | 重试不产生重复消息；`MaxOpenRequests=1` 是幂等的硬性要求 |
| `Offsets.Initial` | `OffsetOldest` | 没有提交过位点的组从最早消息读起，便于本地调试 |

`sarama.NewClient` 建立连接（发现 broker、拉取元数据，不订阅任何 topic），管理操作再从 client 派生 `sarama.ClusterAdmin`。

连通性用 `make health` 验证，预期打印 broker 数、controller 与元数据刷新耗时：

```bash
make health
```

```text
== Cluster health ==
  client addresses   : localhost:9092
  metadata refresh   : OK (4ms)
  brokers            : 1
  controller         : broker#1 localhost:9092
```

> sarama 采用懒连接，`Broker.Connected()` 在没发过请求前一直是 `false`，直接打印会误判连通性；要看元数据刷新是否成功。

## 生产消息

生产端要验证两件事：消息真的落盘（broker 返回 partition + offset 才算数），以及 key 与分区的关系稳定（分区内有序的前提）。

同步生产逐条等 ACK，返回每条消息的真实落点。`make produce` 同步生产 10 条小消息，预期打印每条的 partition 与 offset：

```bash
make produce
```

关键代码只有几行，消息带 key 与 headers（`source`、`seq`），同步模式拿 broker 回执：

```go
msg := &sarama.ProducerMessage{
    Topic: topic,
    Key:   sarama.StringEncoder(key),
    Value: sarama.ByteEncoder(body),
    Headers: []sarama.RecordHeader{
        {Key: []byte("source"), Value: []byte("kafka-demo")},
    },
}
partition, offset, err := producer.SendMessage(msg) // broker-confirmed
```

输出里同一 key 每次落在同一分区（哈希分区器 `hash(key) % 分区数`）。3 个 key 可能只落到 2 个分区，`partition 2 -> 0 records` 属正常——哈希不保证均匀。

异步生产攒批发出，吞吐高一个量级。`make produce-async` 异步生产 200 条，预期打印批量回执统计：

```bash
make produce-async
```

本机实测小消息：同步约 400 条/秒，异步约 13000 条/秒，差距全部来自“是否逐条等一个网络往返”。异步模式必须把 `Successes()` 与 `Errors()` 两个 channel 读干净，否则内部阻塞、内存上涨：

```go
go func() { for msg := range producer.Successes() { _ = msg } }()
go func() { for err := range producer.Errors() { log.Println(err) } }()
```

## 按分区直接消费

不加入消费组也能读：位点只是分区内的一个数字，可以从任意位置读起，且不提交位点——反复执行不改变任何状态，适合核对某条消息在不在。

`make consume` 从各分区读 10 条，预期打印 partition / offset / key / headers / value：

```bash
make consume
```

等价的直接分区读取用 `ConsumePartition`，指定分区与起点（`oldest` / `newest` 或具体数字）：

```go
pc, err := consumer.ConsumePartition(topic, partition, sarama.OffsetOldest)
for msg := range pc.Messages() {
    fmt.Println(msg.Partition, msg.Offset, string(msg.Key), string(msg.Value))
}
```

## 消费组与位点提交

多个消费者组成消费组（consumer group）订阅同一 topic：组内分区独占分配，一个分区同一时刻只属于一个成员；处理完把位点提交到 `__consumer_offsets`，崩溃或重启后从位点续读。

`make group` 以组方式消费 10 条，预期日志出现 rebalance 记录，之后 `make lag` 显示堆积减少：

```bash
make group
```

消费组循环的骨架（完整实现在 [`internal/kafkax/consumer.go`](https://github.com/zq-xu/zq-xu.github.io/blob/master/docs/public/demos/kafka/internal/kafkax/consumer.go)）：

```go
handler := &GroupHandler{OnMessage: func(msg *sarama.ConsumerMessage) { /* handle */ }}
for {
    if err := group.Consume(ctx, []string{topic}, handler); err != nil {
        log.Println(err)
    }
    if ctx.Err() != nil {
        return
    }
}
```

三个容易出错的点：

- **`Consume` 必须放在 for 循环里**：rebalance 时它是正常返回（不是出错），只调一次的话组内成员变化后就“看起来不消费了”。
- **位点语义**：`MarkMessage` 只是本地标记（标记的是 offset+1），真正落盘靠 `Commit`。自动提交 + 处理失败 = 可能丢；手动提交 + 成功后再提交 = 至少一次，重复靠业务幂等兜底。
- **退出前补最后一次提交**：按 `--commit-every N` 提交时，尾部不足 N 条不补提交会重复消费，`Cleanup` 里要补一次 `Commit`。

限额消费（`--limit N`）是并发下的真实错误现场：每个分区各自判断 `count < limit` 会超收（3 分区并发、`--limit 6` 曾实收 9 条）。正确做法是把“判断 + 计数”放进同一把锁，抢不到名额的分区直接返回且不 `MarkMessage`——位点不推进，消息下次还能读，“少消费”不会变成“丢消息”：

```bash
go run . group --limit 20 --manual-commit --commit-every 5
```

预期提交总量正好 20，`make lag` 显示堆积正好减少 20。

## Topic 管理

Topic 的增删查改走 `sarama.ClusterAdmin`，make 目标覆盖日常操作：

```bash
make topics       # topic list with partitions and replication, expect demo topics listed
make create       # create demo-topic (3 partitions, retention 1h), expect it to appear
make describe     # partitions, leader, ISR and offset range of demo-topic
make config       # effective config values and where each comes from
make delete       # delete demo-topic, expect other topics untouched
```

两个实现细节：

- **建 topic 是异步的**：`CreateTopic` 返回成功 ≠ 元数据可见，要轮询到能 describe（示例项目的 `WaitTopicVisible`）。
- **ISR 为空是重要信号**：leader 没有同步副本，`acks=all` 的写入会失败（生产上是故障前兆）。

`--retention` 用 Go duration（`24h`、`168h` 默认 7 天），底层写入 `retention.ms`；`--cleanup` 可选 `delete` / `compact` / `compact,delete`。

## 消费组列表与堆积

消费有没有跟上，只有 lag（堆积条数 = 最新位点 − 已提交位点）一个可靠信号。`make lag` 打印每分区与合计堆积：

```bash
make lag
```

```text
== Consumer lag group=demo-group topic=demo-topic ==
  PARTITION  COMMITTED  END  LAG
  0          3          217  214
  1          2          73   71
  2          1          102  101
  total lag: 386 records
```

`Committed` 显示 `none`（值为 -1）表示该组在此分区从未提交，整段算未消费。组列表与状态用 `make groups`，预期打印组名、状态与成员数：

```bash
make groups
```

`Empty` 是常态——进程退出后位点仍保留（默认 7 天，`offsets.retention.minutes`），不是“组没了位点也丢了”。

## 端到端一键回归

`make e2e` 把七步串起来做断言，任何一步失败以非 0 退出码结束，可放进 CI（持续集成）：

```bash
make e2e                                 # temporary topic, deleted when finished
go run . e2e --messages 500              # a larger data set
go run . e2e --topic my-topic --keep     # reuse your own topic and keep it
```

| 步骤 | 断言 | 为什么必须有 |
|---|---|---|
| 1 连接 | broker 可发现、controller 可用 | 没有元数据，后面都是空谈 |
| 2 topic | 创建后元数据可见 | 覆盖异步建 topic 的时序问题 |
| 3 生产 | N 条全部拿到 ACK | 覆盖压缩、幂等、acks 全链路 |
| 4 分区 | 同一 key 落同一分区 | 有序性前提成立 |
| 5 消费 | 收满 N 条且分区内 offset 单调递增 | 不重不漏不乱序 |
| 6 位点 | 堆积回到基线 | 位点真的提交了；用基线而非硬编码 0，非空 topic 也能复用 |
| 7 清理 | 删临时消费组与临时 topic | 可重复执行，不污染集群 |

## 常见问题

| 现象 | 大概率原因 | 怎么查 |
|---|---|---|
| 所有命令都连不上 | 容器没起 / 端口没映射 | `make kafka-status` |
| 能连上但一直卡住 | `ADVERTISED_LISTENERS` 是容器内地址 | 核对 [Kafka 本地部署与运行](./local-deployment.md) 的 advertised 配置 |
| `create` 成功但 `describe` 说没有 | 建 topic 异步 | 项目用 `WaitTopicVisible` 兜底；手动先 `make topics` |
| 消费组突然不消费 | rebalance 后没重新调 `Consume` | 确认 `ConsumeGroup` 里有 for 循环 |
| 手动提交后仍重复消费 | 尾部未提交 | 看 `Cleanup` 是否补了 `Commit()` |
| e2e 在旧 topic 上失败 | 基线不是 0 却按 0 断言 | 断言应“回到基线”，而不是 lag=0 |

## 附录：项目结构与设计

完整项目在 [`docs/public/demos/kafka`](https://github.com/zq-xu/zq-xu.github.io/tree/master/docs/public/demos/kafka)：

```text
docs/public/demos/kafka/
├── main.go                 # entry point
├── cmd/                    # one file per subcommand (cobra)
│   └── topic/              # the topic group lives in its own package
├── internal/
│   ├── cli/                # flags, connection plumbing
│   ├── kafkax/             # all sarama interaction, returns data only
│   └── verify/             # the 7 e2e assertions, one file per step
├── scripts/kafka.sh        # cluster lifecycle (bind-mount storage)
├── Makefile                # shortcuts: kafka-*, health, produce, e2e, ...
└── go.mod
```

| 目录 | 负责 | 不负责 |
|---|---|---|
| `cmd/` | 参数解析、输出格式、退出码 | 不碰 Kafka 协议细节，不做断言 |
| `internal/cli/` | 全局参数绑定、连接封装、topic 名解析 | 不写业务逻辑，不打印 |
| `internal/kafkax/` | 全部 Kafka 交互：配置、生产、消费、topic、lag | 不打印，不决定退出码 |
| `internal/verify/` | 七步断言流程与计数 | 不直接调 sarama |

分层的好处：换输出格式只改 `cmd`，复用能力直接调 `kafkax`，而 e2e 用的封装与子命令完全相同——e2e 通过即每个子命令依赖的能力都通过。代码约定：一个子命令一个文件；参数放各自的 flags 结构体，不用包级可变变量；函数不超过 50 行；连接开关由 `cli.WithClient` / `cli.WithAdmin` 统一处理。

命令总览：

| 命令 | 作用 |
|---|---|
| `health` | 连通性：broker / controller / topic 数 |
| `topic create/list/describe/config/delete` | topic 管理 |
| `produce` | 生产，`--async` 异步，`--keys` 控制 key 轮换 |
| `consume` | 按 `--partition` / `--offset` 直读，不入组 |
| `group` | 组消费，`--limit` 精确限额，`--manual-commit` 手动提交 |
| `lag` / `groups` | 堆积与消费组列表 |
| `e2e` | 端到端 7 步断言 |

## 参考资料

- [Apache Kafka 官方文档](https://kafka.apache.org/documentation/)
- [sarama：示例项目使用的 Go 客户端](https://github.com/IBM/sarama)
- [franz-go：另一个常用 Go 客户端](https://github.com/twmb/franz-go)
- [cobra：命令行框架](https://github.com/spf13/cobra)

代码与脚本：[docs/public/demos/kafka](https://github.com/zq-xu/zq-xu.github.io/tree/master/docs/public/demos/kafka)
· 相关：[Kafka 核心模型与选型](./introduction.md) · [Kafka 本地部署与运行](./local-deployment.md) · [系列目录](./index.md)

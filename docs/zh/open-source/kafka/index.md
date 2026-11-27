---
description: Kafka 本地实践系列：核心模型与选型、用一条 docker run 起单机 KRaft 集群（数据落宿主目录）、再用 Golang 客户端把生产、消费、消费组与位点等常用功能逐个用起来。
date: 2026-11-12
recommend: 1
tag:
 - Kafka
tags:
 - Kafka
 - Golang
 - Docker
categories:
 - Open Source
---

# Kafka

这个系列用一个真实的本地环境把 Kafka 走一遍：先弄清它是什么、为什么这么设计、什么时候该用；再用一条 `docker run` 在本机起一个可用的单机集群；最后落到代码，用 Golang 客户端把常用功能逐个用起来。

* [Kafka 核心模型与选型](./introduction.md)：一张全链路图串起 producer → topic → partition → offset → consumer group 的关系，以及副本角色、日志存储与 acks 写入确认，再给出核心能力、典型用途、性能量级与选型对比。
* [Kafka 本地部署与运行](./local-deployment.md)：单机 KRaft（Kafka Raft）集群的完整 `docker run`、参数解释、Makefile 与脚本管理、冒烟自测、宿主目录数据持久化与排错。
* [Golang 客户端连接与使用](./golang-client.md)：sarama 连接与配置、同步 / 异步生产、按分区直读、消费组与位点提交、Topic 管理、堆积查询，以及七步端到端回归。

建议按顺序阅读：先把概念建立起来，再把集群跑起来，最后把客户端功能用起来。已经有可用集群的，可以直接看 Golang 客户端连接与使用。


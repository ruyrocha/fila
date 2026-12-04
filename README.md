# fila

Everyone waits their turn, exactly once :)

## What?

`fila` is a Kafka-compatible message broker in C++20, using only the standard
library and raw Linux system calls. It speaks the Kafka wire protocol, so
existing producers, consumers and tools connect to it unchanged. It has topics,
partitions, replication, consumer groups, retention and log compaction.

## Why?

Kafka is the backbone of event streaming, and its guarantees are subtle:
exactly-once delivery depends on several components agreeing under failure.
`fila` rebuilds those guarantees and lets Kafka's own clients and an outside
checker decide whether they hold.

## Hardcore feature

Consensus and transactions:

- Its own Raft implementation for cluster metadata, in the style of Kafka's
  KRaft mode
- Partition replication with in-sync replicas, leader election and high
  watermarks
- Idempotent producers with sequence numbers per partition
- The full transaction coordinator: transactional IDs, producer fencing,
  two-phase commit across partitions with transaction markers, and
  `read_committed` consumers
- Consumer group coordination with rebalancing

## Verifiable

- The official Java client, librdkafka and kafka-python, including their
  transactional APIs, work against `fila` unchanged.
- Kafka's command-line tools (topics, console producer and consumer, consumer
  groups) work against it.
- Transactional histories under crashes, partitions and clock skew pass the Elle
  checker with no lost, duplicated or aborted-but-visible messages.
- On the same hardware, `fila`'s throughput and latency are published side by
  side with Apache Kafka's.

## Scope

About 9 weeks: wire protocol and log storage; Raft metadata; partition
replication; consumer groups; idempotent producers; transaction coordinator;
Elle harness and benchmarks.

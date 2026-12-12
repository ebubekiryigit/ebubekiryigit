# Ebubekir Yiğit

I’m a Systems Architect at VLMedia. I work with backend and systems teams to design and operate Linux infrastructure and databases across multiple data centers. My work spans 400+ dedicated servers and KVM instances and includes database failover and recovery, bare-metal automation, production rollouts, and on-call. I also build and use AI-assisted workflows for incident investigation, code review, and database workload analysis.

## Featured

- **[PhpRedis · RedisCluster pipelining](https://github.com/phpredis/phpredis/pull/2798)**. I implemented cross-shard pipelines with ordered replies and support for single-slot transactions within a pipeline. If a batch may have partially executed, the client closes affected connections and leaves retry decisions to the caller.
- **[PhpRedis · Redis 8.12 set-member expiration](https://github.com/phpredis/phpredis/pull/3056)**. I implemented all ten set-member expiration commands for `Redis` and `RedisCluster` and verified replica routing for the four read-only TTL commands.
- **[PhpRedis · 6.4.0 release testing](https://github.com/phpredis/phpredis/issues/3002#issuecomment-7344422372)**. I ran the upstream test suite 24 times across RC2 and RC3 with Redis and Valkey. Targeted checks reproduced session-locking and read-timeout regressions, and I retested fixes on `develop` and a locally patched RC3 build.
- **[ioredis · Sentinel replica preference and fallback](https://github.com/redis/ioredis/pull/2221)**. I added the opt-in `slave-master` role to prefer a replica and fall back to the primary when Sentinel reports no eligible replicas. Replica preference is reevaluated on reconnect.
- **[ioredis · Sentinel retry ordering](https://github.com/redis/ioredis/pull/2246)**. I fixed how Sentinel discovery advances after connection failures.
- **[ioredis · Cluster Pub/Sub subscriber routing](https://github.com/redis/ioredis/pull/2176)**. I added `subscriberNodeRole` so classic Pub/Sub subscribers can connect to replicas only. The subscriber policy is independent of ordinary read routing.
- **[Blackbox · Linux incident diagnostics](https://github.com/ebubekiryigit/blackbox-ebpf)**. I maintain an eBPF flight recorder that preserves a bounded window of disk I/O, scheduler delays, TCP activity, and OOM events for offline incident analysis.

**[Full contribution history](contributions.md)**

# Contribution history

## Upstream pull requests

| Project | Contribution | Status | PR |
| --- | --- | --- | --- |
| PhpRedis | Add native cross-shard pipelining with single-slot transaction blocks | Open | [#2798](https://github.com/phpredis/phpredis/pull/2798) |
| PhpRedis | Prevent crashes when commands target uncovered RedisCluster slots | Merged | [#2948](https://github.com/phpredis/phpredis/pull/2948) |
| PhpRedis | Fix ownership of RedisCluster multi-key arguments | Open | [#2954](https://github.com/phpredis/phpredis/pull/2954) |
| PhpRedis | Fix `XCLAIM` and `XAUTOCLAIM` reply leaks in RedisCluster | Open | [#2955](https://github.com/phpredis/phpredis/pull/2955) |
| PhpRedis | Free pending transaction callbacks on object destruction | Open | [#2956](https://github.com/phpredis/phpredis/pull/2956) |
| PhpRedis | Authenticate RedisCluster seeds restored from the slot cache | Open | [#2957](https://github.com/phpredis/phpredis/pull/2957) |
| PhpRedis | Fix `MOVED` recovery when the previous primary has no replicas | Open | [#2958](https://github.com/phpredis/phpredis/pull/2958) |
| PhpRedis | Add Redis 8.12 set-member expiration commands | Open | [#3056](https://github.com/phpredis/phpredis/pull/3056) |
| ioredis | Correct Sentinel retry ordering after node connection failures | Merged | [#2246](https://github.com/redis/ioredis/pull/2246) |
| ioredis | Add node-role selection for Cluster Pub/Sub subscribers | Merged | [#2176](https://github.com/redis/ioredis/pull/2176) |
| ioredis | Apply the selected node’s connection timeout to Cluster subscribers | Merged | [#2220](https://github.com/redis/ioredis/pull/2220) |
| ioredis | Add replica-first Sentinel routing with primary fallback | Merged | [#2221](https://github.com/redis/ioredis/pull/2221) |
| xsock | Correct EOF logging during normal disconnects | Merged | [#1](https://github.com/bahadrix/xsock/pull/1) |

## Release testing and independent reviews

| Area | Work | Reference |
| --- | --- | --- |
| PhpRedis 6.4.0 RC2 | Completed 12 upstream test-suite runs across Redis 6.2, 7.4, and 8.12. Targeted checks reproduced session-locking and pooled-connection timeout regressions. | [RC2 report](https://github.com/phpredis/phpredis/issues/3002#issuecomment-7344422372) |
| PhpRedis 6.4.0 RC3 | Completed 12 more suite runs across Redis and Valkey. Retested fixes on `develop` and a locally patched RC3 build, and proposed release-note wording for cross-slot partial writes. | [Retest](https://github.com/phpredis/phpredis/issues/3002#issuecomment-7356972118) · [RC3 report](https://github.com/phpredis/phpredis/issues/3002#issuecomment-7480615989) |
| Cluster transactions | Found that a stale `WATCH` after `discard()` could abort the next transaction. The maintainer reproduced the regression and fixed it in the PR. | [#3067](https://github.com/phpredis/phpredis/pull/3067#issuecomment-7496207844) |
| Exception handling | Tested how exception codes report connection failures and partially executed transactions. The maintainer reproduced the findings and revised the PR. | [#3026](https://github.com/phpredis/phpredis/pull/3026#issuecomment-7410996361) |
| Pub/Sub | Verified recovery with a live publisher after a callback exception and resubscription on the same object after an idle timeout. | [#3061](https://github.com/phpredis/phpredis/pull/3061#issuecomment-7495970387) |
| Cluster `MGET` | Compared the base and proposed builds, isolated a pre-existing serializer failure, and flagged a result ownership issue. | [#2963](https://github.com/phpredis/phpredis/pull/2963#issuecomment-7358218624) |
| ioredis Sentinel fallback | Tested a maintainer-proposed two-client alternative in production and documented how it affects persistent connection usage after replicas recover. | [#2221 follow-up](https://github.com/redis/ioredis/pull/2221#issuecomment-6791876903) |

## Issue reports and triage

| Project | Work | Reference |
| --- | --- | --- |
| PhpRedis | Reported node connection leaks during failover remapping. | [#2949](https://github.com/phpredis/phpredis/issues/2949) |
| PhpRedis | Proposed Redis 8.12 set-member expiration support. | [#3030](https://github.com/phpredis/phpredis/issues/3030) |
| ioredis | Reported Sentinel discovery skipping endpoints or repeatedly selecting the same one. | [#2222](https://github.com/redis/ioredis/issues/2222) |
| MongoDB PHP Driver | Proposed a timestamp-based `ObjectId` factory for range queries. | [PHPC-2782](https://jira.mongodb.org/browse/PHPC-2782) |
| PhpRedis | Retested a reported redirect loop after a cluster restart. | [#2351](https://github.com/phpredis/phpredis/issues/2351#issuecomment-6132935527) |
| PhpRedis | Retested connection timeout behavior after a replica reboot. | [#2515](https://github.com/phpredis/phpredis/issues/2515#issuecomment-6133097473) |
| PhpRedis | Reproduced delayed signal handling during blocking Redis reads. | [#2839](https://github.com/phpredis/phpredis/issues/2839#issuecomment-7391344828) |

## Project examples

- **[Go and NATS JetStream](https://github.com/ebubekiryigit/go-nats-jetstream-example)**. A runnable example of publishing and consuming JetStream messages in Go, with an accompanying [write-up on the VLMedia Tech Blog](https://medium.com/vlmedia-tech/distributed-message-streaming-in-golang-using-nats-jetstream-29f28be66dc6).

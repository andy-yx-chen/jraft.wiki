# TLA+ Spec for Raft

[See this project](https://github.com/ongardie/raft.tla/blob/master/raft.tla)

# My implementation experience

## Timer

## Log Compaction

My log compaction implementation is triggered by distance between the current commit index and last compact index, this is driven by a MUST requirement that **LastLogIndex sending by the leader must not be compacted by any followers** (keep in mind that the leader's commit index could be less than followers), this is proved by the following,
![prove of compaction correctness](http://www.andytech.net/media/images/IMG_20160414_202651.jpg)

## Atomic operations

## Performance

### Log accessing pattern

### Raft & Log

### What can be paralleled

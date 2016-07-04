# TLA+ Spec for Raft

[See this project](https://github.com/ongardie/raft.tla/blob/master/raft.tla)
However, it's lack of timer module, so only safety could be proved

# My implementation experience

## Timer

The spec does not have any stuff for timer, except timeout operation. Actually, controlling timer is so painful, as you need to decide when to reset the timer without affecting the safety or liveness, for example, when a follower receives a heartbeat, should it reset the timer immediately or reset the timer after it handles the heartbeat? We need to keep in mind that an election timeout is extreme expensive, as the whole cluster may be brought down for some time. so my principle is to try not to timeout while guarantee the progress.

There could be some improvements to remove heartbeat from the algorithm, then the RPC traffic will be greatly reduced and instead of requestVote, we could directly use voteFor, and choose the server which has the latest log as well as highest Id as the leader. 

## Log Compaction

My log compaction implementation is triggered by distance between the current commit index and last compact index, this is driven by a MUST requirement that **LastLogIndex sending by the leader must not be compacted by any followers** (keep in mind that the leader's commit index could be less than followers), this is proved by the following,
![prove of compaction correctness](http://www.andytech.net/media/images/IMG_20160414_202651.jpg)

## Atomic operations

All state read/write including the timer operation must be atomic operations, this is every important, unless proved, don't try to parallel any operations by reading/writing states or resetting timers at the same time. 

## Performance

### Log accessing pattern

### Raft & Log

### What can be paralleled

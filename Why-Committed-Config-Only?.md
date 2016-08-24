Regarding to bug [Membership Change Issue in Thesis](https://groups.google.com/forum/#!topic/raft-dev/t4xj6dJTP6E), theoretically, yes, it's safe to add/remove a server to/from a cluster at a time. The problem is what if "at a time" cannot be met? as in distributed systems, "at a time" means many concurrent work to be done.

with the log store, it's very easy to ensure that only one uncommitted config change is allowed, however uncommitted means there may not be a majority set of servers knows about the change, so, it's possible that a majority set of servers still allow config change, if more than one config changes are happening at the same time, then the correctness cannot be guaranteed.

with loading committed config only, the correctness could be always kept during the membership changes, the prove is as below (copied from code comment), however, this change makes it impossible to remove an offline server in a cluster that only has two servers (dead cluster). Actually, for two-server cluster, the bug does not apply, because if a leader is down, no leader could be elected, so the offline leader will always have the latest log, no obsoleted log could happen in its log store, so it's quite easy to have a code fix to make sizeof(cluster)==2 as an exception.

            /**
            * I found this implementation is also a victim of bug https://groups.google.com/forum/#!topic/raft-dev/t4xj6dJTP6E
            * As the implementation is based on Diego's thesis
            * Fix:
            * We should never load configurations that is not committed,
            *   this prevents an old server from replicating an obsoleted config to other servers
            * The prove is as below:
            * Assume S0 is the last committed server set for the old server A
            * |- EXITS Log l which has been committed but l !BELONGS TO A.logs =>  Vote(A) < Majority(S0)
            * In other words, we need to prove that A cannot be elected to leader if any logs/configs has been committed.
            * Case #1, There is no configuration change since S0, then it's obvious that Vote(A) < Majority(S0), see the core Algorithm
            * Case #2, There are one or more configuration changes since S0, then at the time of first configuration change was committed,
            *      there are at least Majority(S0 - 1) servers committed the configuration change
            *      Majority(S0 - 1) + Majority(S0) > S0 => Vote(A) < Majority(S0)
            * -|
            */
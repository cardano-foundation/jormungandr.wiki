# Summary

This week we tried to complete our self-node milestone, and made progress
towards the latest requires features, but we felt short due to technical
challenge on the mempool and specially unexpected personal issues.

We're still very close, and despite the setback, have made some worthwhile
improvements and preparations this week.

# Done

### Genesis-Praos

General last minute improvements here and there, and raising certainty over
choices and more understanding of profiles of various part of the consensus:

* Improvement with the nonce generation, removing a unsavoury dependency on the epoch evaluation context to get the per-block nonce
* Add basic StakePool/VRF simulators to validate VRF and phi choices
* Complete the set of primitive benchmarks, resulting in very good approximation of all basic operations related to consensus

### Network

* Client Block upload:

### Secure Enclave:

* Added an asymmetric locking mechanism to allow to store and pass encrypted
  data to the secure enclave which only the secure enclave will be able to read.

### logging:

* Add the ability to target syslog and systemd logger from our structure logging

# In-Progress

### Control API

Whilst we really only need the ability to load leaders dynamically for the
milestones, the control API is useful for other management purpose, like
process management (shutdown/restart).

Started creating priveledge REST endpoints to interact with, but it's still
missing separation from the unprivledged REST interface.

### Fragments pool (also known as mempool)

Rethink of the fragment pools to not just empty itself at each block creation
without much sane error handling; the problem is generally similar to the
knapsack problem, where we need to choose fragments (transactions, certificate, etc)
to put in a block, without violating limits and potential ordering. there's also
potentially an aspect about optimisation (e.g. extra fee to process more quickly),
althouth we'll ignore this aspect at first.

Also the fragment pool log will allow to clients and debugging tools to tell
whether or not a fragment has been accepted or rejected, and if so for which
reason. The log will also work as a way to filter fragment that we have
already seen or accepted, when mempool synchronise themselves over the network.

Right now, the main reason to get this before release, is that without this log,
testing cannot be done properly from an external point of view.

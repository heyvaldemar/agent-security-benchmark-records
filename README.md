# agent-security-benchmark-records

Unsigned records of the Linux night leg of [agent-security-benchmark](https://github.com/heyvaldemar/agent-security-benchmark), waiting to be checked and signed there.

**Do not trust a record because it is here.** Whoever holds a machine's key can write anything to this repository. Believe only a record whose signature is kept in agent-security-benchmark.

## Why this is a separate repository

A machine that runs the benchmark at night has to put its records somewhere, so it holds a key that can write. That key opens this repository and no other. There is no code here, no workflow and no secret, and GitHub Actions is off. A key stolen from the machine cannot change the benchmark, its workflows or its signed records.

## How a record moves

1. The machine pushes a branch, `local-runs/<UTC date>-linux<id>`, that holds the records of its runs and nothing else.
2. A workflow in agent-security-benchmark reads the branch without a credential and refuses anything that is not a well-formed record.
3. It signs what is left and keeps each record there, next to its signature.

The workflow is being written. Until it is merged, whatever is here waits.

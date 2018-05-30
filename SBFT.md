## Simplified Byzantine Fault Tolerance (SBFT)

###  Quick overview of SBFT

SBFT is a permissioned voting based consensus.

In this algorithm, the block's validator is a known entity. It could be a regulator in a business network for example. This validator creates and proposes a new block of transactions. In a SBFT consensus, a certain number of nodes must accept the block, depending on the number of faulty nodes.

In such a system, 2f+1 nodes at minimum must accept the new block in a business network, where f is the number of faulty nodes.

For example, let's take a system with 30 participants. There are 5 faulty nodes in the network. For the new block to be validated, 11 (=2x5+1) nodes must accept the block. If the number of faulty nodes goes up to 10, 21 (=2x10+1) nodes must agree on the new block.

Faulty in this sense could be malicious or non functioning nodes.

**Pros:** Faster than Proof of Work, better scalability.

**Cons:** Tendency to centralization. One validator proposes the next block.

### References

[SBFT: a Scalable Decentralized Trust Infrastructure for Blockchains](https://arxiv.org/pdf/1804.01626.pdf)

[Chain: Simplified Byzantine Fault Tolerance (SBFT)](http://sammantics.com/blog/2016/7/27/chain-1)

[Quick overview of consensus possibilities in a blockchain](https://dev.to/damcosset/quick-overview-of-consensus-possibilities-in-a-blockchain--2d24)
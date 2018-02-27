* All transactions on the blockchain must be validated through mining in the case of a PoW consensus system, of which Ethereum and Bitcoin are currently using  
> Mining is a process of validating a transaction or block in a network by the process of complex algorithms to prove and validate the correctness of the transaction and thereby add the new block to the chain 
via [Medium](https://medium.com/@karthik.seshu/cryptocurrency-proof-of-work-vs-proof-of-stake-e1eee1420b10)
**What does this mean?**
    * Transactions take time to be processed. On average, you will wait 15-30 seconds waiting for a transaction to be validated on an Ethereum public network, like Rinkeby. [Click here for current stats on the Rinkeby network](https://www.rinkeby.io/#stats)
* To participate in a public Ethereum network, like calling methods on a solidity smart contract, you must be connected to an active node and have an account with ether because every transaction costs a certain number of gas
>Every operation that can be performed by a transaction or contract on the Ethereum platform costs a certain number of gas
>When it comes to actually paying for the gas, the transaction fee is charged as a certain number of ether
via [Ethereum Stack Exchange](https://ethereum.stackexchange.com/questions/3/what-is-meant-by-the-term-gas)
**What does this mean?**
    * You have to either run a full Ethereum node locally while developing using a CLI, like [geth](https://github.com/ethereum/go-ethereum/wiki/geth) or use a service like [Infura](https://infura.io/) to act as your portal into a network
# Blockchain
> It is an immortal, immutable, openly accessible ledger of all transactions which have happened in the network since its inception. 
> New transactions are registered and compiled in batches called "blocks" at regular time intervals; the blocks are created via the process called [mining] and added to the end of the "chain" of all the existing blocks, hence the name for the system. Blockchain's existence allows every user to verify the fact that every specific transaction has indeed taken place at a specific moment in time.
via [CoinTelegraph](https://cointelegraph.com/tags/blockchain)
### Overview Links
[Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf) . 
[Interactive Blockchain overview](https://anders.com/blockchain/) . 
[Decentralization and the Architecture of Trust by Andreas M. Antonopoulos](https://www.youtube.com/watch?v=wSRN8PUhHX0)

# Bitcoin
The concept of the blockchain was introduced in the [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf) by Satoshi Nakamoto in 2008. In the whitepaper, Nakamoto discusses how this decentralized & immutable public ledger, or blockchain, could be used to create a decentralized digital currency. Bitcoin's primary purpose is to enable financial transactions, but the blockchain technology has been extended to other [use cases](https://hackernoon.com/popular-use-cases-of-blockchain-technology-you-need-to-know-df4e1905d373):
* [Identity](https://selfkey.org/)
* [Digital Assets](https://www.iconomi.net/)
* [Voting](https://horizonstate.com/)
* [Distributed Storage](https://sia.tech/)  
And finally, perhaps the most well known: 
* [Smart Contracts](https://www.ethereum.org/)

# Ethereum 
> Ethereum is an open-source, public, blockchain-based distributed computing platform and operating system featuring smart contract functionality.
via [Wikipedia](https://en.wikipedia.org/wiki/Ethereum)

## Breakdown
* **open-source** - The entirety of the Ethereum codebase can be [found online](https://github.com/ethereum)
* **public** - The Ethereum Platform is a public network where all participants can view any transaction that has ever been confirmed on the network and anyone can connect to and execute transactions on the network
* **blockchain-based** - The Ethereum Platform is secured by blockchain technology
* **operating system** - Each public node in the Ethereum network has a Turing-complete virtual machine, called the EVM (Ethereum Virtual Machine), that allows nodes to execute code
* **smart contract** - Code can live and be executed on the Ethereum network through the deployment of smart contracts, or pieces of code that live on the blockchain

## Ethereum Network
There are many Ethereum networks. Most people are familiar with the public Ethereum network where production code is deployed.
    * Localhost 8545 - local ethereum node
    * Public Test Networks
        * Development environment which you can create free ethereum 
        * Rinkeby Test Network
    * Local Test Networks
        * Ganache provides local test network
        * Remix solidity - virtualized ethereum network
        * Custom RPC - some remote network at address
* Nodes
    * Running an Ethereum client - EVM
    * Anyone can run a node
    * Every node has a copy of the blockchain
* Blockchain
    * Distributed database where everyone has a copy of every transaction that’s ever happened on the network
* Connect to network
    * Developers
        * web3.js
    * Consumers
        * Metamask
            * Create account and interact with network
            * Creating new ethereum account
                * Send money and deploy smart contracts
                * Mnemonic
* Account
    * Account address
        * Unique identifier
    * Public key 
        * Combine public key and private key to create password to send funds to other counts
        * Hexadecimal numbers
            * Put in javascript console to get base 10 number
    * Private key
        * Do not share 
        * Unlikely people with guess key 
* Transaction
    * Attributes
        * Nonce - nonsense - amount of transactions sender has made
        * gasPrice - amount of ether sender is willing to pay per unit of gas - unit of work to get transaction processed
        * startGase/gasLimit - max units of gas transaction can use
        * v / r / s
            * Data that can be used to derive senders account address
            * One way process via the sender’s private key to generate these values
            * Securitizes the transaction 
    * Send a transaction to only one node
        * Node assembles several transactions into a block
        * Executes validation logic - mining
* Mining
    * Hash - digital fingerprint - deterministic
    * Try to determine nonce that creates a certain hash with data in transaction
    * Blockchain
        * Each block contains hash of previous block
        * If you modify previous block need to re-mine all later blocks
            * Older blocks are more secure
            * Would need an immense amount of computing power
    * Distributed blockchain
        * Can compare most recent hash to see if anything in the past was modified
    * Balances
        * Coinbase - create coins
        * Evaluated based on transactions no balance on accounts
* Ethereum
    * Hash less than some target number
        * Hash difficulty is determined by how high or low number is
        * Convert hexadecimal number to base 10 and see if less than hash difficulty
        * Basically guessing over and over
        * Proof of Work - Have to execute many hashes 0 to nonce that solves problem
        * When node finds solution needs to announce to others in the network
        * Target block time - Want to solve a block every ~15 seconds
            * This is dynamic and adjusted based on computing availability on network
* Smart Contract
    * Attributes
        * Balance
        * Storage - data relevant to contract/app
        * Code - machine code for contract. Our compiled is compiled down to machine code
* Accounts
    * External accounts
        * Replicated on all networks belong to people
    * Contract Instances
        * Only exist on one network - need to redeploy to any new networks
        * Take contract source code and deploy contract instance to multiple networks
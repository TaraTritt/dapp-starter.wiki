# Blockchain

> It is an immortal, immutable, openly accessible ledger of all transactions which have happened in the network since its inception.
> New transactions are registered and compiled in batches called "blocks" at regular time intervals; the blocks are created via the process called [mining] and added to the end of the "chain" of all the existing blocks, hence the name for the system. Blockchain's existence allows every user to verify the fact that every specific transaction has indeed taken place at a specific moment in time.
> via [CoinTelegraph](https://cointelegraph.com/tags/blockchain)

### Overview Links

[Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)  
[Interactive Blockchain overview](https://anders.com/blockchain/)  
[Decentralization and the Architecture of Trust by Andreas M. Antonopoulos](https://www.youtube.com/watch?v=wSRN8PUhHX0)

![How the blockchain works](http://usblogs.pwc.com/emerging-technology/wp-content/uploads/2016/11/blockchain-infographic.0.png)
Source: [pwc](http://usblogs.pwc.com/emerging-technology/a-primer-on-blockchain-infographic/)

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
> via [Wikipedia](https://en.wikipedia.org/wiki/Ethereum)

## Breakdown

* **open-source** - The entirety of the Ethereum codebase can be [found online](https://github.com/ethereum)
* **public** - The Ethereum Platform is a public network where all participants can view any transaction that has ever been confirmed on the network and anyone can connect to and execute transactions on the network
* **blockchain-based** - The Ethereum Platform is secured by blockchain technology, which was first introduced in the [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)
* **operating system** - Each public node in the Ethereum network has a Turing-complete virtual machine, called the EVM (Ethereum Virtual Machine), that allows nodes to execute code
* **smart contract** - Code can live and be executed on the Ethereum network through the deployment of smart contracts, or pieces of code that live on the blockchain

## Smart Contracts
Ethereum is the most well known blockchain platform that allows for the execution of code. 
Smart contracts for Ethereum are written in the contract-oriented, high-level language called [Solidity](https://solidity.readthedocs.io/en/develop/introduction-to-smart-contracts.html)

## Ethereum Network

An Ethereum Network refers to a network of nodes all of which are running either the EVM (Ethereum Virtual Machine) or some emulated version of it. Each node contains a copy of every transaction that has ever been confirmed on the network.

There are many Ethereum networks. Most people are familiar with the public Ethereum network where production code is deployed.

### Other Networks

* Public Test Networks
  * Development environment which you can create free ethereum
  * Rinkeby Test Network
* Run your own local private network by running ethereum nodes with tools like [geth](https://github.com/ethereum/go-ethereum/wiki/geth)
* Local Test Networks
  * [Ganache](http://truffleframework.com/docs/ganache/using), formerly known as the TestRPC, provides a local test network
  * [Remix Solidity](https://remix.ethereum.org/) provides a JavaScript VM that emulates a local network
  * Custom RPC - some remote network at an address

## Connecting to a network

* Developers

  * [web3.js](https://github.com/ethereum/web3.js/) - JavaScript API that can be used to execute transactions on a network

* Consumers
  * [Metamask](https://metamask.io/)
    * You can create a new ethereum account and interact with network. This account can be across all public networks
    * Send money and deploy smart contracts
    * Actually generates a mnemonic that can be used to generate several accounts with public / private key pairs
  * [Brave Browser](https://www.brave.com/) - has MetaMask installed by default
  * [Mist Browser](https://github.com/ethereum/mist)

# Other Terms

### Blockchain

Account

> A public & private keypair that "holds" your funds.
> Your funds are actually stored on the blockchain, not in the wallet or account.

* Hexidecimal format
* Example: `0x06A85356DCb5b307096726FB86A78c59D38e08ee`

Public Key

> In cryptography, you have a keypair: the public and private key.
> You can derive a public key from a private key, but cannot derive a private key from a public key.

* Shared with other nodes in the network when trying to have your transactions confirmed to verify that the transaction has been signed by you and is authorized
* Hexidecimal format
* Example: `0xC2D7CF95645D33006175B78989035C7c9061d3F9`
  [See here for more details on public key encryption](https://bitzuma.com/posts/six-things-bitcoin-users-should-know-about-private-keys/)

Private key

> You use this to send funds from an account.

* Used to sign your transactions, which can then be verified by others by your public key
* This should never be shared with others, otherwise they could steal funds from your account
* A private key is sufficiently long enough that it is impossible to guess with modern computing power

Mneumonic

> Another fancy version of your private key, that is actually used to derive multiple private keys.

Term definitions above via [MyEtherWallet](https://myetherwallet.github.io/knowledge-base/getting-started/ethereum-glossary.html)

Transaction

> Transaction: a transaction is a digitally signed message authorizing some particular action associated with the blockchain. In a currency, the dominant transaction type is sending currency units or tokens to someone else; in other systems actions like registering domain names, making and fulfilling trade offers and entering into contracts are also valid transaction types.

### Ethereum Blockchain

Contract

> An account which contains, and is controlled by, EVM code. Contracts cannot be controlled by private keys directly; unless built into the EVM code, a contract has no owner once released.

Ether

> The primary internal cryptographic token of the Ethereum network. Ether is used to pay transaction and computation fees for Ethereum transactions.

Gas

> A measurement roughly equivalent to computational steps. Every transaction is required to include a gas limit and a fee that it is willing to pay per gas; miners have the choice of including the transaction and collecting the fee or not. If the total number of gas used by the computation spawned by the transaction, including the original message and any sub-messages that may be triggered, is less than or equal to the gas limit, then the transaction processes. If the total gas exceeds the gas limit, then all changes are reverted, except that the transaction is still valid and the fee can still be collected by the miner. Every operation has a gas expenditure; for most operations it is ~3-10, although some expensive operations have expenditures up to 700 and a transaction itself has an expenditure of 21000.

Term definitions above via [Ethereum Github Wiki](https://github.com/ethereum/wiki/wiki/Glossary)

DApp
> DApp, or decentralized application, is an application that leverages blockchain technology. For this application we are using a Solidity smart contract in the backend and React for the frontend

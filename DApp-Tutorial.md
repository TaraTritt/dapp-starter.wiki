This is a tutorial that uses the [Sample Simple Auction Contract](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/contracts/SampleContract.sol) from this repo, which is derived from the [Solidity documentation](https://solidity.readthedocs.io/en/develop/solidity-by-example.html#simple-open-auction) with a few changes.

# Introduction to development on Ethereum

## Ethereum

> Ethereum is an open-source, public, blockchain-based distributed computing platform and operating system featuring smart contract functionality.
> via [Wikipedia](https://en.wikipedia.org/wiki/Ethereum)

* **open-source** - The entirety of the Ethereum codebase can be [found online](https://github.com/ethereum)
* **public** - The Ethereum Platform is a public network where all participants can view any transaction that has ever been confirmed on the network and anyone can connect to and execute transactions on the network
* **blockchain-based** - The Ethereum Platform is secured by blockchain technology, which was first introduced in the [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)
* **operating system** - Each public node in the Ethereum network has a Turing-complete virtual machine, called the EVM (Ethereum Virtual Machine), that allows nodes to execute code
* **smart contract** - Code can live and be executed on the Ethereum network through the deployment of smart contracts, or pieces of code that live on the blockchain

## Core technologies

### Public Key Cryptography

> Public-private key cryptography is a class of encryption methods that require the creation of two separate keys; the “private key” known only to the owner, and the “public key” which is known to anyone. It has several useful attributes, the first is the ability of anyone to encrypt data with a public key that can only be decrypted by the private key. The second is the ability of the private key holder to sign a piece of information using their private key in such a way that it can be verified by anyone holding the public key, without giving any information away about the private key. This second attribute is used for the accounts system in a DCN, and forms the basis of sending transactions.

#### Further Reading

[Six Things Bitcoin Users Should Know about Private Keys](https://bitzuma.com/posts/six-things-bitcoin-users-should-know-about-private-keys/)
[Bitcoin Mining -Cryptography](https://chrispacia.wordpress.com/2013/09/07/bitcoin-cryptography-digital-signatures-explained/)

### Cryptographic Hash Function

> A hash function is a function that takes one piece of information of any size and maps it to another piece of data of a fixed size i.e. a 1MB file or a 500KB file when run through a hash function would produce two separate ‘hashes’ 128 bits in length. A Cryptographic Hash Function is one that performs this function but also fulfils three important requirements: it does so in a way that no information is given on what input data produced the hash (non reversible), it does so in a way that a minor change in the input change gives a very different output hash, that the hash cannot be calculated except using the hash function (no shortcuts), that there is an extremely low probability that two different inputs will produce the same hash.

#### Further Reading

[Bitcoin Mining – Mechanics](https://chrispacia.wordpress.com/2013/09/02/bitcoin-mining-explained-like-youre-five-part-2-mechanics/)

### Peer to peer networking

> Unlike the Client Server model peer-to-peer networks consist of networks of computers connected to one another directly without sending requests to any server. All computers taking part in the network are considered to be ‘peers’ and have equal standing within the network as one another. Peer to Peer networks generally rely on the peers being altruistic and sharing at least as many resources as they take from the network

## Crypto Economic Technologies

### The Blockchain

![How the blockchain works](http://usblogs.pwc.com/emerging-technology/wp-content/uploads/2016/11/blockchain-infographic.0.png)
Source: [pwc](http://usblogs.pwc.com/emerging-technology/a-primer-on-blockchain-infographic/)

> A blockchain in all it’s incarnations is a database type designed specifically for use in a DCN. It can hold any information, and can set rules on how information is updated. Its primary feature is that it is updated in discrete chunks called ‘blocks’ which are ‘chained’ together using hashes of the previous blocks content. A blockchain contains not only the information that is currently stored in the database, but also every change made to the database in its history. Known as the state and transactions respectively it makes for a database with a complete custodial history that cannot be altered without altering every subsequent block. A private key always signs ‘Transactions’ or requests to change the state of the database, and the signature is stored in the blockchain.

#### Further Reading

[Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)  
[Interactive Blockchain overview](https://anders.com/blockchain/)  
[Decentralization and the Architecture of Trust by Andreas M. Antonopoulos](https://www.youtube.com/watch?v=wSRN8PUhHX0)

### Proof of Work

> Originally envisioned as a spam prevention system proof of work is a simple method for proving that you have _probably_ performed a large number of mathematical operations. It is implemented in the majority of cases using a cryptographic hash function; given an arbitrary piece of data, (like a list of transactions and the header of a block) you must find a second piece of data which, when combined with the first, produces a hash that has certain characteristics (like a number of trailing zeros). Because it is impossible to predict what second piece of data will produce the required hash, you must randomly iterate through possible data until you find one that produces the hash you require.

#### Further Reading

[Proof of Work vs Proof of Stake](https://medium.com/@karthik.seshu/cryptocurrency-proof-of-work-vs-proof-of-stake-e1eee1420b10)

## Ethereum Technologies

### Ethereum Virtual Machine

> The Ethereum Virtual Machine is the primary innovation of the Ethereum project. This is a virtual machine designed to be run by all participants in a peer to peer network, it can read and write to a blockchain both executable code and data, Verify digital signatures, and is able to run code in a quasi-Turing complete manner. It will only execute code when it receives a message verified by a digital signature, and the information stored on the blockchain tells it is appropriate to do so.

### The Decentralized Consensus Network and the Generalised Blockchain

> Ethereum is a peer to peer network where every peer stores the same copy of a blockchain database and runs an Ethereum virtual machine to maintain and alter it’s state. Proof of work is integrated into the blockchain technology by making the creation of a new block require all members of the network undertake the proof of work. Consensus is achieved via incentivization for peers to always accept the longest chain of blocks in the blockchain by distribution of a cryptographic token of value: ‘ether’.

> This leaves us with a new piece of technology that does not fit within the client-server model nor does it qualify as a traditional peer-to-peer network as its existence is incentivised meaning it can be relied upon to provide a consistent deterministic service.

> Because of its distributed nature and built in cryptographic security it can act as a third party, capable of arbitrating trustlessly, and without interference from outside parties. Through the use of cryptocurrencies decisions made by software can have financial consequences for people, organisations or even other software.

Term definitions above via the [Ethereum DApps For Beginners Blog](https://dappsforbeginners.wordpress.com/tutorials/introduction-to-development-on-ethereum/):

<p>
    <details>
        <summary>
            <b>Other Terms</b>
        </summary>
        <h4>Blockchain</h4>
        <ul>
            <li>
                <h5>Account</h5>
                <blockquote>
                    <p> A public & private keypair that "holds" your funds. Your funds are actually stored on the blockchain,
                        not in the wallet or account.
                    </p>
                </blockquote>
                <ul>
                    <li>Hexidecimal format</li>
                    <li>Example: `0x06A85356DCb5b307096726FB86A78c59D38e08ee`</li>
                </ul>
            </li>
            <li>
                <h5>Public Key</h5>
                <blockquote>
                    <p>In cryptography, you have a keypair: the public and private key. You can derive a public key from a private
                        key, but cannot derive a private key from a public key.
                    </p>
                </blockquote>
                <ul>
                    <li>Shared with other nodes in the network when trying to have your transactions confirmed to verify that
                        the transaction has been signed by you and is authorized</li>
                    <li>Hexidecimal format</li>
                    <li>Example: `0xC2D7CF95645D33006175B78989035C7c9061d3F9`</li>
                    <li>[See here for more details on public key encryption](https://bitzuma.com/posts/six-things-bitcoin-users-should-know-about-private-keys/)</li>
                </ul>
            </li>
            <li>
                <h5>Private key</h5>
                <blockquote>
                    <p> You use this to send funds from an account.
                    </p>
                </blockquote>
                <ul>
                    <li>Used to sign your transactions, which can then be verified by others by your public key</li>
                    <li>This should never be shared with others, otherwise they could steal funds from your account</li>
                    <li>A private key is sufficiently long enough that it is impossible to guess with modern computing power</li>
                </ul>
            </li>
            <li>
                <h5>Mneumonic</h5>
                <blockquote>
                    <p> Another fancy version of your private key, that is actually used to derive multiple private keys.
                    </p>
                </blockquote>
                <ul>
                    <li>Used to sign your transactions, which can then be verified by others by your public key</li>
                    <li>This should never be shared with others, otherwise they could steal funds from your account</li>
                    <li>A private key is sufficiently long enough that it is impossible to guess with modern computing power</li>
                </ul>
            </li>
            <li>
                <h5>Transaction</h5>
                <blockquote>
                    <p> Transaction: a transaction is a digitally signed message authorizing some particular action associated
                        with the blockchain. In a currency, the dominant transaction type is sending currency units or tokens
                        to someone else; in other systems actions like registering domain names, making and fulfilling trade
                        offers and entering into contracts are also valid transaction types.
                    </p>
                </blockquote>
                <ul>
                    <li>Used to sign your transactions, which can then be verified by others by your public key</li>
                    <li>This should never be shared with others, otherwise they could steal funds from your account</li>
                    <li>A private key is sufficiently long enough that it is impossible to guess with modern computing power</li>
                </ul>
            </li>
            <h4>Ethereum</h4>
            <li>
                <h5>Contract</h5>
                <blockquote>
                    <p> An account which contains, and is controlled by, EVM code. Contracts cannot be controlled by private
                        keys directly; unless built into the EVM code, a contract has no owner once released.
                    </p>
                </blockquote>
                <ul>
                    <li>Used to sign your transactions, which can then be verified by others by your public key</li>
                    <li>This should never be shared with others, otherwise they could steal funds from your account</li>
                    <li>A private key is sufficiently long enough that it is impossible to guess with modern computing power</li>
                </ul>
            </li>
            <li>
                <h5>Ether</h5>
                <blockquote>
                    <p> The primary internal cryptographic token of the Ethereum network. Ether is used to pay transaction and
                        computation fees for Ethereum transactions.
                    </p>
                </blockquote>
                <ul>
                    <li>Used to sign your transactions, which can then be verified by others by your public key</li>
                    <li>This should never be shared with others, otherwise they could steal funds from your account</li>
                    <li>A private key is sufficiently long enough that it is impossible to guess with modern computing power</li>
                </ul>
            </li>
            <li>
                <h5>Gas</h5>
                <blockquote>
                    <p> A measurement roughly equivalent to computational steps. Every transaction is required to include a gas
                        limit and a fee that it is willing to pay per gas; miners have the choice of including the transaction
                        and collecting the fee or not. If the total number of gas used by the computation spawned by the
                        transaction, including the original message and any sub-messages that may be triggered, is less than
                        or equal to the gas limit, then the transaction processes. If the total gas exceeds the gas limit,
                        then all changes are reverted, except that the transaction is still valid and the fee can still be
                        collected by the miner. Every operation has a gas expenditure; for most operations it is ~3-10, although
                        some expensive operations have expenditures up to 700 and a transaction itself has an expenditure
                        of 21000.
                    </p>
                </blockquote>
                <ul>
                    <li>Used to sign your transactions, which can then be verified by others by your public key</li>
                    <li>This should never be shared with others, otherwise they could steal funds from your account</li>
                    <li>A private key is sufficiently long enough that it is impossible to guess with modern computing power</li>
                </ul>
            </li>
        </ul>
    </details>
</p>

# Intro

DApp, or decentralized application, is an application that leverages blockchain technology. For this application we are using a Solidity smart contract in the backend and React for the frontend

This is intended as an overview of DApp development and avoids giving specific implementation details.

See the instructions on the homepage of this [repo](https://github.com/TaraTritt/dapp-starter#getting-started) for specific commands and code samples.

_This repo only details one way of building a DApp, but it is definitely not the only way, nor are we prescribing this to be the best way. The Ethereum Development world is in a constant state of change and these steps could very well change_

## Prerequisites

* You have a working Solidity smart contract (.sol) ready to be deployed

## Compile Contract

Compile your solidity contract (.sol). This generates several outputs, but the primary ones we are concerned with are:

* ABI - Application Binary Interface. It details all the contract's function and arguments, so that the JavaScript code can make calls to your contract
* Bytecode - the acual bytecode of the contract that will be deployed to the blockchain and run on the EVM (Ethereum Virtual Machine)

## Deploy Contract

In order to interact with your contract code on any Ethereum network you must deploy it.

This is done by creating a contract creation transaction and broadcasting it to the network, so that the transaction can be verified and included in the blockchain.

Once this is done, you will receive an address where an instance of your contract has been deployed.

Whenever you deploy your contract a new instance will be created at a new address. These instances have no connection to one another aside from containing the same deployed bytecode, therefore you must save the address where your contract is deployed.

* A common pattern to deal with this issue is to use the [Factory Pattern](https://ethereum.stackexchange.com/questions/13415/is-there-a-simple-contract-factory-pattern?rq=1)

## Define Web3 Provider for App

Web3.js is a JavaScript library that allows you to interact with a local or remote ethereum node, using a HTTP or IPC connection. This allows you to do things, like deploy your contracts, make calls to your contract, and get information on your accounts.

All Web3 instances need a provider in order to connect to a specific Ethereum network and allow it to send messages to network.

* If you want to connect to a virtual network, you can use tools like [Ganache CLI](https://github.com/trufflesuite/ganache-cli)
* If you want to connect to a public network, you have to connect to an actual node in the network using a tool like [Infura](https://infura.io/) or running your own full ethereum node with a tool like [geth](https://github.com/ethereum/go-ethereum)
* MetaMask also injects a web3 instance with a provider into your browser, which can also be leveraged in your app code

_During the deployment phase you probably used a web3 instance with some provider as well in order to deploy your contract, but in this step we are referring to the provider for your application_

## Define Web3 Contract Instance for App

Once an instance for your contract has been succesfully deployed, you have to let Web3 know which instance of your contract it should call.

## Call Contract via Web3 in App

Using Web3, write code that allows your users to interact with your contract and display your contract's storage data in your app.

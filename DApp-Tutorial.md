This tutorial is broken down into the following sections:

1.  [Ethereum & Blockchain Overview](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#ethereum--blockchain-overview)
2.  [DApp Tech Stack](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#built-with)
3.  [Solidity Contract Development](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#developing-the-smart-contract)
4.  [Compiling the Contract](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#compiling-our-contract)
5.  [Deploying the Contract](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#deploying-our-contract)
6.  [Developing DApps](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#developing-our-frontend-app)

# Ethereum & Blockchain Overview

## Ethereum

![Ethereum Logo](https://lawnmower.io/images/asset_logos/ETH.png)

> Ethereum is an open-source, public, blockchain-based distributed computing platform and operating system featuring smart contract functionality.
> via [Wikipedia](https://en.wikipedia.org/wiki/Ethereum)

* **open-source** - The entirety of the Ethereum codebase can be [found online](https://github.com/ethereum)
* **public** - The Ethereum Platform is a public network where all participants can view any transaction that has ever been confirmed on the network and anyone can connect to and execute transactions on the network
* **blockchain-based** - The Ethereum Platform is secured by blockchain technology, which was first introduced in the [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)
* **operating system** - Each public node in the Ethereum network has a Turing-complete virtual machine, called the EVM (Ethereum Virtual Machine), that allows nodes to execute code
* **smart contract** - Code can live and be executed on the Ethereum network through the deployment of smart contracts, or pieces of code that live on the blockchain

#### Further Reading

[How Does Ethereum Work](https://medium.com/@preethikasireddy/how-does-ethereum-work-anyway-22d1df506369)

[Ethereum Overview](http://truffleframework.com/tutorials/ethereum-overview)

## Core technologies

### Public Key Cryptography

> Public-private key cryptography is a class of encryption methods that require the creation of two separate keys; the “private key” known only to the owner, and the “public key” which is known to anyone. It has several useful attributes, the first is the ability of anyone to encrypt data with a public key that can only be decrypted by the private key. The second is the ability of the private key holder to sign a piece of information using their private key in such a way that it can be verified by anyone holding the public key, without giving any information away about the private key. This second attribute is used for the accounts system in a DCN, and forms the basis of sending transactions.

#### Further Reading

[Six Things Bitcoin Users Should Know about Private Keys](https://bitzuma.com/posts/six-things-bitcoin-users-should-know-about-private-keys/)

[Bitcoin Mining - Cryptography](https://chrispacia.wordpress.com/2013/09/07/bitcoin-cryptography-digital-signatures-explained/)

### Cryptographic Hash Function

> A hash function is a function that takes one piece of information of any size and maps it to another piece of data of a fixed size i.e. a 1MB file or a 500KB file when run through a hash function would produce two separate ‘hashes’ 128 bits in length. A Cryptographic Hash Function is one that performs this function but also fulfils three important requirements: it does so in a way that no information is given on what input data produced the hash (non reversible), it does so in a way that a minor change in the input change gives a very different output hash, that the hash cannot be calculated except using the hash function (no shortcuts), that there is an extremely low probability that two different inputs will produce the same hash.

#### Further Reading

[Bitcoin Mining – Mechanics](https://chrispacia.wordpress.com/2013/09/02/bitcoin-mining-explained-like-youre-five-part-2-mechanics/)

### Peer to peer networking

> Unlike the Client Server model peer-to-peer networks consist of networks of computers connected to one another directly without sending requests to any server. All computers taking part in the network are considered to be ‘peers’ and have equal standing within the network as one another. Peer to Peer networks generally rely on the peers being altruistic and sharing at least as many resources as they take from the network

## Blockchain Technologies

### The Blockchain

![How the blockchain works](http://usblogs.pwc.com/emerging-technology/wp-content/uploads/2016/11/blockchain-infographic.0.png)
Source: [pwc](http://usblogs.pwc.com/emerging-technology/a-primer-on-blockchain-infographic/)

> A blockchain in all its incarnations is a database type designed specifically for use in a DCN. It can hold any information, and can set rules on how information is updated. Its primary feature is that it is updated in discrete chunks called ‘blocks’ which are ‘chained’ together using hashes of the previous blocks content. A blockchain contains not only the information that is currently stored in the database, but also every change made to the database in its history. Known as the state and transactions respectively it makes for a database with a complete custodial history that cannot be altered without altering every subsequent block. A private key always signs ‘Transactions’ or requests to change the state of the database, and the signature is stored in the blockchain.

#### Further Reading

**Highly Recommended**: [Interactive Blockchain overview](https://anders.com/blockchain/)<br/>
[Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)  
[Decentralization and the Architecture of Trust by Andreas M. Antonopoulos](https://www.youtube.com/watch?v=wSRN8PUhHX0)

### Proof of Work

> Originally envisioned as a spam prevention system proof of work is a simple method for proving that you have _probably_ performed a large number of mathematical operations. It is implemented in the majority of cases using a cryptographic hash function; given an arbitrary piece of data, (like a list of transactions and the header of a block) you must find a second piece of data which, when combined with the first, produces a hash that has certain characteristics (like a number of trailing zeros). Because it is impossible to predict what second piece of data will produce the required hash, you must randomly iterate through possible data until you find one that produces the hash you require.

#### Further Reading

[Proof of Work vs Proof of Stake](https://medium.com/@karthik.seshu/cryptocurrency-proof-of-work-vs-proof-of-stake-e1eee1420b10)

## Ethereum Technologies

### Ethereum Virtual Machine

> The Ethereum Virtual Machine is the primary innovation of the Ethereum project. This is a virtual machine designed to be run by all participants in a peer to peer network, it can read and write to a blockchain both executable code and data, Verify digital signatures, and is able to run code in a quasi-Turing complete manner. It will only execute code when it receives a message verified by a digital signature, and the information stored on the blockchain tells it is appropriate to do so.

### The Decentralized Consensus Network and the Generalized Blockchain

> Ethereum is a peer to peer network where every peer stores the same copy of a blockchain database and runs an Ethereum virtual machine to maintain and alter it’s state. Proof of work is integrated into the blockchain technology by making the creation of a new block require all members of the network undertake the proof of work. Consensus is achieved via incentivization for peers to always accept the longest chain of blocks in the blockchain by distribution of a cryptographic token of value: ‘ether’.

> This leaves us with a new piece of technology that does not fit within the client-server model nor does it qualify as a traditional peer-to-peer network as its existence is incentivized meaning it can be relied upon to provide a consistent deterministic service.

> Because of its distributed nature and built in cryptographic security it can act as a third party, capable of arbitrating trustlessly, and without interference from outside parties. Through the use of cryptocurrencies decisions made by software can have financial consequences for people, organizations or even other software.

Term definitions above via the [Ethereum DApps For Beginners Blog](https://dappsforbeginners.wordpress.com/tutorials/introduction-to-development-on-ethereum/):

<p>
    <details>
        <summary>
            <b>Other Terms</b>
        </summary>
        <h3>Blockchain</h3>
        <ul>
            <li>
                <h4>Account</h4>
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
                <h4>Public Key</h4>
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
                    <li><a href="https://bitzuma.com/posts/six-things-bitcoin-users-should-know-about-private-keys/">See here for more details on public key encryption</a></li>
                </ul>
            </li>
            <li>
                <h4>Private key</h4>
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
                <h4>Mnemonic</h4>
                <blockquote>
                    <p> Another fancy version of your private key, that is actually used to derive multiple private keys.
                    </p>
                </blockquote>
            </li>
            <li>Term definitions above via 
                <a href="https://myetherwallet.github.io/knowledge-base/getting-started/ethereum-glossary.html">MyEtherWallet</a>
            </li>
            <li>
                <h4>Transaction</h4>
                <blockquote>
                    <p> Transaction: a transaction is a digitally signed message authorizing some particular action associated
                        with the blockchain. In a currency, the dominant transaction type is sending currency units or tokens
                        to someone else; in other systems actions like registering domain names, making and fulfilling trade
                        offers and entering into contracts are also valid transaction types.
                    </p>
                </blockquote>
            </li>
          </ul>
          <h3>Ethereum</h3>
          <ul>
            <li>
                <h4>Contract</h4>
                <blockquote>
                    <p> An account which contains, and is controlled by, EVM code. Contracts cannot be controlled by private
                        keys directly; unless built into the EVM code, a contract has no owner once released.
                    </p>
                </blockquote>
            </li>
            <li>
                <h4>Ether</h4>
                <blockquote>
                    <p> The primary internal cryptographic token of the Ethereum network. Ether is used to pay transaction and
                        computation fees for Ethereum transactions.
                    </p>
                </blockquote>
            </li>
            <li>
                <h4>Gas</h4>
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
            <li>
                Term definitions above via the <a href="https://github.com/ethereum/wiki/wiki/Glossary">Ethereum Github Wiki</a>
            </li>
        </ul>
    </details>
</p>

# DApp Intro

DApp, or decentralized application, is an application that leverages blockchain technology. For this application we are using Ethereum & a deployed Solidity smart contract for the backend and React for the frontend

For this tutorial we will be developing a simple auction Ethereum DApp. This tutorial uses the [Sample Simple Auction Contract](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/contracts/SampleContract.sol) from this repo, which is derived from the [Solidity documentation](https://solidity.readthedocs.io/en/develop/solidity-by-example.html#simple-open-auction) with a few small changes.

There's also an [error index](https://github.com/TaraTritt/dapp-starter/wiki/Error-Index) of common errors you may run into while developing.

# Built With

### Tech Stack

![Tech Stack](https://i.imgur.com/LGOMaxf.png)

<div>Icons made by <a href="http://www.freepik.com" title="Freepik">Freepik</a> from <a href="https://www.flaticon.com/" title="Flaticon">www.flaticon.com</a> is licensed by <a href="http://creativecommons.org/licenses/by/3.0/" title="Creative Commons BY 3.0" target="_blank">CC 3.0 BY</a></div>

* [Solidity](https://solidity.readthedocs.io/en/develop/) - The programming language for implementing Ethereum Smart Contracts

* [solc](https://github.com/ethereum/solc-js) - JavaScript bindings for the Solidity compiler

  From [ethereum/compile.js](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/compile.js)

  ```javascript
  const contractPath = path.resolve(
    __dirname,
    "contracts",
    "<Your Contract>.sol"
  );
  const source = fs.readFileSync(contractPath, "utf-8"); // path and encoding
  const output = solc.compile(source, 1).contracts;
  ```

* [web3.js](https://web3js.readthedocs.io/en/1.0/) - A JavaScript library that allows you to interact with a local or remote ethereum node, using a HTTP or IPC connection. This allows you to do things, like deploy your contracts, make calls to your contract, and get information on your accounts.

  * This project is using the 1.0.0-beta.30 version, versions 0.xx.xx do not support promises or the async / await syntax, only callbacks were supported.
  * **Please be aware that much of the documentation you find online is for versions 0.xx.xx [click here](https://web3js.readthedocs.io/en/1.0/) for the 1.0 documentation.**

  From [pages/index.js](https://github.com/TaraTritt/dapp-starter/blob/master/pages/index.js)

  ```javascript
   static async getInitialProps() {
    const auctionEndTime = await contract.methods.auctionEndTime().call();
    return { auctionEndTime };
  }
  ```

  * Metamask also automatically injects a web3 library with a provider into any page you are browsing, which is used in the app when available

  From [ethereum/web3.js](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/web3.js)

  ```javascript
  if (typeof window !== "undefined" && typeof window.web3 !== "undefined") {
    // we are in the browser and metamask is running
    // get metamask instance that injects web3 into all web pages
    // this will not work if user does not metamask installed
    web3 = new Web3(window.web3.currentProvider);
  } else {
    // we are on the server or the user is not running metamask
    const provider = new Web3.providers.HttpProvider(
      "<Infura Provider URL with Access Key>"
    );
    web3 = new Web3(provider);
  }
  ```

* [truffle-hdwallet-provider](https://github.com/trufflesuite/truffle-hdwallet-provider) - Wallet-enabled Web3 provider that can be used to sign transactions for addresses derived from a 12-word mnemonic.

  From [ethereum/deploy.js](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/deploy.js)

  ```javascript
  const provider = new HDWalletProvider(
    "<MetaMask Mnemonic phrase>", //mnemonic generates many accounts
    "<Infura Provider URL with Access Key>" //provider url with access key
  );
  const web3 = new Web3(provider);
  ```

* [Next.js](https://learnnextjs.com/) - a minimalist framework for server side rendered React applications

  * To add another page just add a React component .js file under the `pages` folder. It can be navigated to via localhost:3000/sample for a pages/sample.js file

* [React](https://reactjs.org/) - a JavaScript library to build dynamic single page applications

  ```javascript
  class Hello extends React.Component {
    render() {
      return <div>Hello {this.props.name}</div>;
    }
  }

  ReactDOM.render(<Hello name="World" />, document.getElementById("container"));
  ```

  Renders:

  `Hello World`

* [Semantic UI React](https://react.semantic-ui.com) - a UI framework that provides a variety of React components for building simple but beautiful interfaces

  From [components/Header.js](https://github.com/TaraTritt/dapp-starter/blob/master/components/Header.js)

  ```javascript
  import React from "react";
  import { Menu } from "semantic-ui-react";

  export default () => {
    return (
      <Menu style={{ marginTop: "10px" }}>
        <Menu.Item>Sample DApp</Menu.Item>
        <Menu.Menu position="right" />
      </Menu>
    );
  };
  ```

## Prerequisites

Install to your computer:

* [Node.js (LTS is recommended)](https://nodejs.org/en/) provides a runtime environment to execute JavaScript on your computer, instead of just a browser. Newer versions of Node also come with npm, the package manager for Node.
  * If you already have node installed, make sure you have at least version 8.0.0 >= of Node.js. You can check your node version by running this command:
  * I recommend installing directly from the [node website](https://nodejs.org/en/) the **LTS** (Long term support) version  **not** the Current version as it is more stable

```shell
node -v
```

Install to your browser:

* [Metamask](https://chrome.google.com/webstore/search/metamask) provides a browser extension that allows you interact with the Ethereum blockchain.

  * After installing, you need to create an account and save the mnemonic phrase for later
  * For this project we are using the Rinkeby Test Network, a public Ethereum network, where you can get free ether to test your smart contracts. Make sure you select the Rinkeby Test Network from the top left corner of the extension - by default the Main Ethereum Network will be selected.

![MetaMask Rinkeby Test Net](https://i.imgur.com/PouXpfD.png)

## Get the code

Clone this repo:

```shell
git clone https://github.com/TaraTritt/dapp-starter.git
```

## Install Dependencies

**If you are on a Windows computer, please execute the command below as an [administrator](https://www.howtogeek.com/194041/how-to-open-the-command-prompt-as-administrator-in-windows-8.1/) first:**

```shell
npm install --global --production windows-build-tools
```

This installs a few build tools that are required to install web3 successfully on a **Windows** machine. You do not need to do run the above command if you are on a **Mac**. You should only have to run this one time since we are installing this module globally by running install with the `--global` flag.

If you have issues with this install see [here](https://github.com/TaraTritt/dapp-starter/wiki/Error-Index#web3)

Using npm, we will install all the dependencies listed in [package.json](https://github.com/TaraTritt/dapp-starter/blob/master/package.json). Make sure to run this command from the root directory of the project:

```shell
npm install
```
* If you have issues running npm install follow the instructions [here](https://github.com/TaraTritt/dapp-starter/wiki/Error-Index#node)

The structure of your project should now be:

```diff
components/ 
ethereum/
contracts/
+ node_modules/  -> our dependencies were installed here
pages/ 
.babelrc 
ADDRESS
package-lock.json
+ package.json -> lists our project's dependencies & any scripts to run our project
next.config.js 
README.md
```

We will address each one of these items over the course of this tutorial.

# Developing the Smart Contract

![Solidity](http://usetech.com/img/logo-solidity.png)

Under the ethereum/contracts folder open [SampleContract.sol](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/contracts/SampleContract.sol)

```diff
components/ 
ethereum/
+   contracts/ -> where we will put our Solidity contract (.sol) files
node_modules/  -> our dependencies were installed here    
pages/ 
.babelrc 
ADDRESS
package-lock.json
package.json -> lists our project's dependencies & any scripts to run our project
next.config.js 
README.md
```

At the top you will notice the Solidity compiler version, this is required for any Solidity smart contract. Solidity is currently undergoing rapid development, so there are constant updates happening to the Solidity syntax and features. This goes for all the technologies we will be using today.

```javascript
pragma solidity ^0.4.17;
```

Solidity is a statically typed language. The main types are:

* `bool`: The possible values are constants `true` and `false`.

```javascript
bool ended;
```

* `int`/`uint`: Signed and unsigned integers. If you are unsure of which to pick, use `uint`

```javascript
uint public highestBid;
```

* `address`: Ethereum address. A unique identifier in hexidecimal format, for example: `0xC2D7CF95645D33006175B78989035C7c9061d3F9`. Your Ethereum account that MetaMask generated for you, has an address, which you can send ether, the cryptocurrency for the Ethereum blockchain. A deployed smart contract also has an address.

* arrays: Arrays can be created for most of the Solidity types.

```javascript
uint[] numbers
```

* `struct`: Provides a way to define new types. Think of them sort of like classes that are used internally in your contract.

```javascript
    struct Bid {
        address bidder;
        uint amount;
        bool refunded;
    }
```

* `mapping`: A key-value pair type, that can be used with most of the Solidity types. Think of them sort of like hashtables.

```javascript
    mapping(address => uint) pendingReturns;
```

Our Auction Smart contract has the following types:

### Storage Variables

Data stored with our contract that represents the contract's state

#### Public

Anything declared public can be called by other contracts or our webapp code and all public storage variables automatically have a getter function created for them to view their value(s).

* `address public beneficiary`: Ethereum address of the account to send the funds of the auction to
* `uint public auctionEnd`: Unsigned int that is the unix timestamp of when our auction ends in seconds since 1970-01-01
* `address public highestBidder`: Ethereum address of our highest bidder
* `uint public highestBid`: Unsigned int of our highest bid
* `mapping(address => uint) pendingReturns`: Mapping of our bidder's addresses to unsigned ints that are equal to the amount of funds that were not winning bids and therefore should be refunded

#### Private

Anything declared private is only accessible internally to the contract. However declaring something private does not mean no one can access its value, since Ethereum is a public blockchain [all data is accessible](https://ethereum.stackexchange.com/questions/7639/who-can-access-private-state-variables). If you want something to be hidden, you must encrypt your data before putting it on the blockchain.

* `bool ended`: Boolean to set if the `endAuction()` function has been called

If you do not specify if a storage variable is public or private, it will default to private, like above.

### Modifiers

Modifiers can be used to easily change the behavior of functions. They are placed on functions like so `function bid() public payable auctionIsOpen`, both `payable` and `auctionIsOpen` are function modifiers that check that ether is being sent with the request and the auction is still open, respectively.

It is good to put conditions that are reused into modifiers so you don't have to repeat code

* `modifier auctionIsOpen()`: Function modifier to check that the auction is still open

### Functions

Any modifications to the blockchain, like modifying the state of your contract through a function execution, must be executed via a signed transaction that is validated and mined. We will see how this works later when we interact with our contract.

#### Constructor

Similar to the constructor in an object oriented language. This is called when you deploy an instance of your contract to the blockchain.

* `function SimpleAuction(uint _biddingTime, address _beneficiary) public`: SimpleAuction constructor that takes a bidding time in seconds that the auction should last and an Ethereum address to send the funds / ether of the auction to

#### Public

* `function bid() public payable auctionIsOpen`: Function to place a bid that requires ether to be sent with the transaction. The ether sent is added to the contract's ether balance
* `function withdraw() public returns (bool)`: Function that allows bidders to withdraw the ether of any bids that were not the winning bid
* `function endAuction() public`: Function that ends the auction if we are past the time of `auctionEnd`

Let's now interact with our smart contract:

Copy the [auction smart contract solidity code](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/contracts/SampleContract.sol), navigate to [Remix](https://remix.ethereum.org/) and paste the contract's code into the browser/ballot.sol tab.

Remix is Solidity browser IDE that you can use to view, develop, and interact with your deployed smart contracts.

Let's create a new instance of our auction contract using Remix's emulated Ethereum environment.
The image below shows you for each step where in Remix you need to go:
![Remix Solidity Steps](https://i.imgur.com/JGa9C9R.png)

1.  Go to the "Run" tab
2.  Make sure under the environment option that the `JavaScript VM` option is selected. This will use an emulated Ethereum network using JavaScript
3.  Make sure you have a copy of you contract pasted in the IDE
4.  Under `SimpleAuction` enter the constructor arguments for the contract.

```javascript
    /// Create a simple auction with `_biddingTime`
    /// seconds bidding time on behalf of the
    /// beneficiary address `_beneficiary`.
    function SimpleAuction(uint _biddingTime, address _beneficiary) public {
        beneficiary = _beneficiary;
        auctionEnd = now + _biddingTime;
    }
```

5.  Let's have an hour long auction, so a `_biddingTime` of `3600` (`_biddingTime` is in seconds so 60 \* 1 hour = 3600 seconds) and our `_beneficiary` can be our account's address, so we will be recieving the funds from this auction. Copy the **second address** from the `Account` dropdown that Remix provides by selecting it then clicking on the copy icon to the left. Then switch back to the first account. These accounts are already funded with test ether as well, which we will need to pay for any transactions.

* Sample SimpleAuction constructor parameters: `3600, "0x9f89f7a1463e1516FA1bADe2e29831e3C874AD41"`
* **In Remix you also have to pass in any addresses as strings**

6.  Click the `Create` button. This will deploy an instance of our contract via a contract creation transaction.

7.  You should see output in the grey bottom left console similar to the text below. This indicates that our transaction to deploy our auction smart contract has been mined and included in a block added to the blockchain. Since we are only using an emulated Ethereum environment at the moment, this transaction is not included on any actual public Ethereum blockchain.

```shell
creation of SimpleAuction pending...
[vm] from:0xca3...a733c, to:SimpleAuction.(constructor), value:0 wei, data:0x606...4ad41, 0 logs, hash:0xec4...a07d9
```

8.  You should also see a new panel on the right side that shows all the public functions of your contract. The pink represent any functions that only read data, the purple represents any functions that modify the state or storage variables of our contract

```
highestBidder
highestBid
beneficiary
auctionEndTime
bid
endAuction
withdraw
```

9.  Let's place a bid by entering `5` under the `Value` input and change the denomination from `wei`, which the smallest unit of ether, to `ether`. This makes it easier to see the ether moving around within our test accounts.

* `Value` here refers to ether you want to send with your transaction, aside from ether sent with the transaction to cover regular transaction costs. You will still have the transaction code subtracted from your account. Then select `bid` in our contract. You should now see under the accounts dropdown that around 5 ether was subtracted + some amount for the transaction cost.

* If you got this error:
  > transact to SimpleAuction.bid errored: VM error: revert.
  > revert The transaction has been reverted to the initial state.
  > Note: The constructor should be payable if you send value. Debug the transaction to get more information.
* This may have been caused by any of the following:
  * You forgot to send an amount in the `Value` input as it says in the error: `The constructor should be payable if you send value`
  * The auction has ended, so this condition in our `auctionIsOpen` function modifier did not evaluate to `true`: `require(now <= auctionEnd);`
  * If you ever get an errors and are unsure of the root cause you can also select the `Debug` button from the grey console to run through the code execution

10. Continue playing with the contract in Remix until you have a good understanding of all the functions

# Compiling Our Contract

Up until this point Remix was automatically compiling our contract for us. We are now going to compile our copy of the contract locally.

Modify [ethereum/compile.js](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/compile.js). This file just reads in our contract (.sol) then compiles it using the solc compiler

* Replace the `<Your Contract>` with your `SampleContract.sol`, like so:

```javascript
const contractPath = path.resolve(__dirname, "contracts", "SampleContract.sol");
```

Compile the contract by executing ethereum/compile.js. **Make sure to execute this command inside the ethereum directory**

```shell
node compile.js
```

This generates several outputs into a [SimpleAuction.json](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/build/SimpleAuction.json) file under the ethereum/build directory, but the primary ones we are concerned with are:

* ABI - Application Binary Interface. It details all the contract's functions and arguments, so that the JavaScript code can make calls to your contract
* Bytecode - the actual bytecode of the contract that will be deployed to the blockchain and run on the EVM (Ethereum Virtual Machine)

```diff
components/ 
ethereum/
+   build/ -> where JSON files, with the bytecode & ABI, created by our compile.js script are placed
+   compile.js -> our contract compile script
    contracts/ -> where we will put our Solidity contract (.sol) files
node_modules/  -> our dependencies were installed here    
pages/ 
.babelrc 
ADDRESS
package-lock.json
package.json -> lists our project's dependencies & any scripts to run our project
next.config.js 
README.md
```

# Deploying Our Contract

In order to interact with your contract code on any Ethereum network you must deploy it to that network.

Deployment is done by creating a contract creation transaction and broadcasting it to the network, so that the transaction can be verified and included in the blockchain. Once the transaction is on the blockchain, you will receive an address where an instance of your contract has been deployed.

We also know every transaction, including a contract creation transaction, requires ether to pay for the transaction mining fee.

There are several public networks that we could deploy our contract to, but we will be deploying our contract to the Public Rinkeby Test Network.

### Rinkeby Ethereum Faucet

To fund our accounts with ether, navigate to and follow the directions below:

[Rinkeby Ethereum Faucet](https://faucet.rinkeby.io/) - This faucet will give you ether for free on the Rinkeby Test Network.

1.  Copy your address from MetaMask by opening up the extension and clicking the ... and then selecting the option "Copy Address to clipboard".

![MetaMask Copy Account Address](https://i.imgur.com/fBWGzfA.png)

2.  Follow the instructions on the Faucet webpage to get your ether and choose the 18.75 ethers option. You will need to create a social media post with your MetaMask account address in the post. The site gives instructions at the bottom of the page. **You cannot directly paste your account address into the input.**
3.  You can verify the ether has been transferred by opening MetaMask and looking to the left under your account to see your ether balance

### Web3.js

We will be using [web3.js](https://web3js.readthedocs.io/en/1.0/) to deploy our contract. Web3.js is a JavaScript library that allows you to interact with a local or remote ethereum node, using a HTTP or IPC connection. This allows you to do things, like deploy your contracts, make calls to your contract, and get information on your accounts.

All Web3 instances need a provider in order to connect to a specific Ethereum network and allow it to send transactions to the network.

* If you want to connect to a virtual network, you can use tools like [Ganache CLI](https://github.com/trufflesuite/ganache-cli)
* If you want to connect to a public network, you have to connect to an actual node in the network using a tool like [Infura](https://infura.io/) to act as your portal into a network or by running your own full ethereum node with a tool like [geth](https://github.com/ethereum/go-ethereum)
* MetaMask also injects a web3 instance with a provider into your browser, which can be leveraged in your application code

We will be using Infura. Setup Infura as our provider by following the steps below:

1.  Sign up for [Infura](https://infura.io/) at https://infura.io/
2.  You should receive an email will all the public Ethereum networks. Save the Rinkeby Test Provider URL, since we are deploying to Rinkeby. For example:

```
Test Ethereum Network (Rinkeby)
https://rinkeby.infura.io/<access_code>
```

In [ethereum/deploy.js](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/deploy.js), you will see that we are setting up an HDWalletProvider instance that takes your Infura provider and your MetaMask mnemonic:

* The mnemonic can be used to access all your MetaMask accounts, since we need an account to sign our contract deployment transaction
* The Infura provider is used by web3 to actually deploy your contract

Modify ethereum/deploy.js to use your MetaMask mnemonic & Infura provider URL:

* Replace the `<MetaMask Mnemonic phrase>` with the MetaMask mnemonic phrase that you saved earlier
* Replace the `<Infura Provider URL with Access Key>` with the Rinkeby Test Provider URL that you saved earlier

```javascript
const provider = new HDWalletProvider(
  "<MetaMask Mnemonic phrase>", //mnemonic generates many accounts
  "<Infura Provider URL with Access Key>" //access key
);
```

Before we can deploy, you also have to modify ethereum/deploy.js to deploy our auction contract specifically.

* Replace the `<Your Contract>` with the SimpleAuction.json, so we deploy the bytecode we built from the previous compilation step

```javascript
const compiledContract = require("./build/SimpleAuction.json");
```

We also have to update the constructor `arguments` passed into the web3.js `Contract.deploy()` function. We will use the same `_biddingTime` argument that we gave when we were using Remix to interact with our contract in the browser, but we have to use a different `_beneficiary` argument since the account address we used last time was created by Remix to use on its own blockchain emulator.

Since we will deploying our contract to the Rinkeby Test Network, we need to use an real account address, which we can get from MetaMask as we did earlier for the [ Rinkeby Faucet](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#rinkeby-ethereum-faucet) to fund our accounts with free ether:

1.  Open up MetaMask
2.  You can copy your address from MetaMask by opening up the extension and clicking the `...` and then selecting the option "Copy Address to clipboard"

Replace in ethereum/deploy.js `<Your MetaMask Account Address>` with the address you just copied:

```javascript
.deploy({
  data: compiledContract.bytecode,
  arguments: [3600, "<Your MetaMask Account Address>"]
})
```

```diff
components/ 
ethereum/
    build/ -> where JSON files, with the bytecode & ABI, created by our compile.js script are placed
    compile.js -> our contract compile script
    contracts/ -> where we will put our Solidity contract (.sol) files
+   deploy.js -> our contract deploy script
node_modules/  -> our dependencies were installed here    
pages/ 
.babelrc 
+ ADDRESS -> where our latest deployed contract's address will be written to
package-lock.json
package.json -> lists our project's dependencies & any scripts to run our project
next.config.js 
README.md
```

Deploy the contract to the Rinkeby Network by running deploy.js. **Make sure to execute this command inside the ethereum directory.** This may take a 15-30 seconds to finish executing, since the transaction needs to be mined. If you have issues executing this script [see here](https://github.com/TaraTritt/dapp-starter/wiki/Error-Index#ethereumdeployjs)

```shell
node deploy.js
```

* Make sure to save the address where contract the contract is deployed. This should be logged to your console as "Contract deployed to `<Contract Address>`". This message is also automatically written to the [ADDRESS](https://github.com/TaraTritt/dapp-starter/blob/master/ADDRESS) file under the root directory
* You can view your deployed contract using [Etherscan for Rinkeby](https://rinkeby.etherscan.io/), a website that allows you to explore the entire Rinkeby blockchain by transaction, address or block number. Just paste your contract's address into the search. There should be one transaction on the address present for the contract creation.
* You can also use Remix again to interact with your deployed contract. Just do the following:
  1.  Select the `Injected Web3` option for `Environment`, this will use MetaMask's injected web3 instance, therefore it should default to displaying Rinkeby since that's the network you are using in MetaMask
  2.  Make sure your contract code is pasted into the IDE, Remix will automatically generate an ABI of your contract, so it knows how to call your contract
  3.  Select your contract
  4.  Then enter the contract address into the `At Address` input and click it
  5.  If you have any errors while working with Remix, try the following:
      * Make sure your MetaMask account is unlocked
      * Refresh Remix if you unlocked your account or are switching environments

Whenever you deploy your contract a new instance will be created at a new address, as we have seen. Therefore the instances of your contract have no connection to one another aside from containing the same deployed bytecode, so you must save the address where your contract is deployed.

* A common pattern to deal with this issue is to use the [Factory Pattern](https://ethereum.stackexchange.com/questions/13415/is-there-a-simple-contract-factory-pattern?rq=1)

# Developing Our Frontend App

In our frontend code, we will use web3.js to execute functions in our contract and read our contract's state. During the deployment phase you probably remember that we used a web3 instance with Infura as our provider, but for our frontend code we can leverage the provider that MetaMask already injects into our browser, else if the user doesn't have MetaMask installed we will fallback to our Infura provider. See [ethereum/web3.js](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/web3.js) where we declare our web3 instance passing in a provider:

```javascript
if (typeof window !== "undefined" && window.web3 !== "undefined") {
  // we are in the browser and metamask is running
  // get metamask instance that injects web3 into all web pages
  // this will not work if user does not metamask installed
  web3 = new Web3(window.web3.currentProvider);
} else {
  // we are on the server or the user is not running metamask
  const provider = new Web3.providers.HttpProvider(
    "<Infura Provider URL with Access Key>"
  );
  web3 = new Web3(provider);
}
```

```diff
components/ 
ethereum/
    build/ -> where JSON files, with the bytecode & ABI, created by our compile.js script are placed
    compile.js -> our contract compile script
    contracts/ -> where we will put our Solidity contract (.sol) files
    deploy.js -> our contract deploy script
+   web3.js -> defines our web3 instance. It will use the injected MetaMask provider for web3.js if it's available, otherwise it will use our Infura provider
node_modules/  -> our dependencies were installed here    
pages/ 
.babelrc 
ADDRESS -> where our latest deployed contract's address will be written to
package-lock.json
package.json -> lists our project's dependencies & any scripts to run our project
next.config.js 
README.md
```

Now that we have a web3.js instance, we will have web3.js create an object of our contract instance, which we can use to interact with our actual contract instance deployed to the blockchain in our JavaScript frontend code.

Modify [ethereum/contract.js](https://github.com/TaraTritt/dapp-starter/blob/master/ethereum/contract.js) to interact with our contract instance for our JavaScript code

* Replace `<Your Contract>` with the contract SimpleAuction.json file under the ethereum/build folder that was created when we compiled our contract, remember that it contains our ABI (Application Binary Instance), an interface that let's our JavaScript code know what functions are available for it to call and how to call them. We access it via `Contract.interface` on the `Contract` object below:

```javascript
import Contract from "./build/SimpleAuction.json";
```

Modify ethereum/contract.js to get your specific deployed contract instance via the address that was logged to the console

* Replace the `<Address of Contract>` with the saved address from the previous deployment step. Your deployed contract address should also have been written to the ADDRESS file under the root directory

```javascript
const instance = new web3.eth.Contract(
  JSON.parse(Contract.interface), // ABI
  "<Address of Contract>" // Deployed contract instance address
);
```

```diff
components/ 
ethereum/
    build/ -> where JSON files, with the bytecode & ABI, created by our compile.js script are placed
    compile.js -> our contract compile script
+   contract.js -> will create a web3.js object of our contract instance that we can use to interact with our actual contract instance on the blockchain
    contracts/ -> where we will put our Solidity contract (.sol) files
    deploy.js -> our contract deploy script
    web3.js -> defines our web3 instance. It will use the injected MetaMask provider for web3.js if it's available, otherwise it will use our Infura provider
node_modules/  -> our dependencies were installed here    
pages/ 
.babelrc 
ADDRESS -> where our latest deployed contract's address will be written to
package-lock.json
package.json -> lists our project's dependencies & any scripts to run our project
next.config.js 
README.md
```

Now that we have our web3.js instance and our web3.js Contract instance completely configured, we can begin writing our frontend code.

## React

### Components

We are using [React](https://reactjs.org/docs/hello-world.html) to develop a dynamic single page application.

React uses `Components` to split the UI into independent and reusable pieces.

A simple component example:

```javascript
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

const element = <Welcome name="Tara" />;
ReactDOM.render(element, document.getElementById("root"));
```

You can view the [CodePen here](https://codepen.io/tmt7rc/pen/Zrdyxm)

This example will render `Hello, Tara` (`<h1>Hello, Tara</h1>`) for the html element: `<div id="root"></div>`.

### Props & State

Every component has access to a `props` and `state` object that can be used to automatically update the UI of your application, just by modifying these objects.

`props` attributes are passed into a component, like the above example for `name="Tara"` on `<Welcome name="Tara" />` and accessed via `this.props.name` in the component itself

`state` attributes can be used to change the internal state of your component as user's interact with your component. For example:

```javascript
class StateExample extends React.Component {
  state = {
    // set initial state
    x: 1
  };

  handleClick = event => {
    //use ES6 arrow function which will bind handleClick to this
    this.setState({
      x: this.state.x + 1
    });
  };

  render() {
    return (
      <div>
        <div>{this.state.x}</div>
        <button onClick={this.handleClick}>Increment</button>
      </div>
    );
  }
}

ReactDOM.render(<StateExample />, document.getElementById("root"));
```

You can view the [CodePen here](https://codepen.io/tmt7rc/pen/paXwpK)

Whenever you want to update the state of your component, you have to call `this.setState({})` and pass in the attribute name and the value you want to update to, like above `this.setState({ x: this.state.x + 1 });`

### Rendering Data

If you want to render your `props` or `state` to your UI, you have to render them with `{}` [brackets], for example `<div>{this.state.x}</div>` or `<h1>Hello, {this.props.name}</h1>` from our previous examples.

### Handling Events

When a user interacts with our app, we might want to execute functions from our contract or read data from our contract, to do this we need to be able to handle user input events.

React uses a special camelCase syntax on any html elements that emit events that you can use to pass in event handlers, for example `onClick={this.handleClick}` on our button from our previous example `<button onClick={this.handleClick}>Increment</button>`.

* Whenever a user clicks this button, our `handleClick()` function will be called

We will use these features to render information about our auction contract's state and place a bid.

## Next.js

We will store any React components that we reuse across our pages under the components/ folder and our React components that represent a page will go under our pages/ folder, which is a special folder used by [Next.js](https://learnnextjs.com/basics/getting-started).

Any React component placed in the pages/ folder will automatically have a page and a route created for it. For example, if we put a React component Bid called `bid.js` under pages/, we would be able to navigate to it through the url route `localhost:3000/bid`. We will go over this when we setup our Bid component.


```diff
components/
ethereum/
    build/ -> where JSON files, with the bytecode & ABI, created by our compile.js script are placed
    compile.js -> our contract compile script
    contract.js -> will create a web3.js object of our contract instance that we can use to interact with our actual contract instance on the blockchain    
    contracts/ -> where we will put our Solidity contract (.sol) files
    deploy.js -> our contract deploy script
    web3.js -> defines our web3 instance. It will use the injected MetaMask provider for web3.js if it's available, otherwise it will use our Infura provider
node_modules/  -> our dependencies were installed here    
+ pages/ -> our Next.js pages folder, where our React Components for each page are placed here. Any component placed here will automatically have it's own route and page in our app created upon startup
+ .babelrc -> our babel configuration file, so we can use absolute paths instead of relative paths
ADDRESS -> where our latest deployed contract's address will be written to
package-lock.json
package.json -> lists our project's dependencies & any scripts to run our project
+ next.config.js -> our configuration for Next.js
README.md
```

Under the pages/ folder we already have an [index.js](https://github.com/TaraTritt/dapp-starter/blob/master/pages/index.js) file, this is the component that will be loaded by default when we start up our app.

In our index.js we already are using our contract object we created with web3 and we are calling the function that returns the public storage variable `auctionEndTime` from our auction contract.

```javascript
import contract from "ethereum/contract"; \\ import our contract object we created with web3 that will call our deployed contract instance
```

```javascript
const auctionEndTime = await contract.methods.auctionEndTime().call(); \\ on the contract object call auctionEndTime to get the value of the public auctionEndTime storage variable
```

You probably noticed the `await` keyword in front of our function call. All of the calls to our contract return a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises), which is an object that represents the eventual completion or failure of an asynchronous operation. We are using the [async / await syntax](https://javascript.info/async-await) that allows us to write our code in a synchronous way, but we must mark any functions that use the `await` keyword with `async`:

```javascript
static async getInitialProps() {
    const auctionEndTime = await contract.methods.auctionEndTime().call();
    console.log(auctionEndTime);
    return { auctionEndTime };
}
```

`getInitialProps()` is a function used by Next.js. It is executed when Next.js is rendering your component on the server. We can put any contract calls that return contract state data we want to display on our page to the user, like when our contract ends.

We can start up our app now to see what our index.js page currently looks like.

* The command below will start a local http server with your app running on port 3000. Navigate to [http://localhost:3000/](http://localhost:3000/). **Make sure to execute this command from the root directory of your project**

```shell
npm start
```

You should see something like this:

![App Image](https://i.imgur.com/TxlpQGF.png)

And in your command prompt / terminal you should see the output of `console.log(auctionEndTime);` from the `getInitialProps()` function, this is because Next.js uses server side rendering to render our React components server side (your machine in this case) then sends the full rendered page to the browser, instead of having the browser render the React Component. This also means when navigating between pages you may notice a small lag, while Next.js renders your page. Check the console or refresh your page if you have issues

## Semantic UI React

In index.js we are also using [Semantic UI](https://react.semantic-ui.com/introduction) React components. They just provide simple and styled UI components that we can use to quickly get a nice interface with minimal effort.

```javascript
<Card
  header="Auction Info"
  description={
    "This auction ends at " +
    moment.unix(this.props.auctionEndTime).format("MM/DD/YYYY, h:mm:ss A")
  }
/>
```

In the [documentation](https://react.semantic-ui.com/introduction) for Semantic UI React you can find all the available components and well documented examples. You can access the configuration for all the examples by selecting `</>` in the right hand corner of each example.

![Semantic UI React](https://i.imgur.com/pI1U5O5.png)

We are now going to create our bidding page.

Create a bid.js file under the pages/ folder and paste in the skeleton for our `Bid` React component implementation:

```javascript
import React, { Component } from "react";

import web3 from "ethereum/web3";
import contract from "ethereum/contract";
import Layout from "components/Layout";

class Bid extends Component {
  render() {
    return (
      <Layout>
        <h3>Place Bid</h3>
      </Layout>
    );
  }
}

export default Bid;
```

You will notice that again we are importing and using the `Layout` component from our components folder. Make sure to include this as your root html element, like above, on any new pages. If you go to [Layout.js](https://github.com/TaraTritt/dapp-starter/blob/master/components/Layout.js), you'll see that it imports our semantic ui css file, which we need on each page:

```javascript
import "semantic-ui-css/semantic.min.css";
```

It also contains our `Header` component, which we also want displayed on each page. Layout.js, is a good place to put any UI elements or imports that you want on all your pages, for example, like a footer.

```diff
+ components/ -> where we put our React components that we reuse across pages, like the Layout component
ethereum/
    build/ -> where JSON files, with the bytecode & ABI, created by our compile.js script are placed
    compile.js -> our contract compile script
    contract.js -> will create a web3.js object of our contract instance that we can use to interact with our actual contract instance on the blockchain    
    contracts/ -> where we will put our Solidity contract (.sol) files
    deploy.js -> our contract deploy script
    web3.js -> defines our web3 instance. It will use the injected MetaMask provider for web3.js if it's available, otherwise it will use our Infura provider
node_modules/  -> our dependencies were installed here    
pages/ -> our Next.js pages folder, where our React Components for each page are placed here. Any component placed here will automatically have it's own route and page in our app created upon startup
.babelrc -> our babel configuration file, so we can use absolute paths instead of relative paths
ADDRESS -> where our latest deployed contract's address will be written to
package-lock.json
package.json -> lists our project's dependencies & any scripts to run our project
next.config.js -> our configuration for Next.js
README.md
```

We also don't need any initial props data from the state of our contract, so we did not include the `getInitialProps` function that was present in our [index.js](https://github.com/TaraTritt/dapp-starter/blob/master/pages/index.js)

For our bid page, we need to create a **form** with:

* an **input** for our bid amount
* a **button** to submit our bid

Thankfully Semantic UI already has these as components. Add this to your other import statements at the top of the file:

```javascript
import { Form, Input, Button } from "semantic-ui-react";
```

Our bid amount should be included in our state object, since it will be change based on user input. We can initialize our state object like so in our component:

```javascript
state = {
  bidAmount: 0
};
```

We will now add the Form component to our `render()` function and configure the Input component. We will set the `onChange` property, which accepts a function that it will call whenever there is a change in the input's value. We are creating an inline function that will update our `this.state.bidAmount` we initialized previously:

```javascript
<Form>
  <Form.Field>
    <Input
      label="Bid Amount in Ether"
      type="number"
      icon="money"
      value={this.state.bidAmount}
      onChange={event => this.setState({ bidAmount: event.target.value })}
    />
  </Form.Field>
  <Button type="submit" primary>
    Place Bid
  </Button>
</Form>
```

When a user clicks on the `Place Bid` button we want the form to submit, the Button component already has the property `type` equal to `submit`, so when we click the form it will automatically submit. We can attach a function to our Form that will be called when we submit it:

```javascript
<Form onSubmit={this.handleOnSubmit}>
```

Create the skeleton for the `handleOnSubmit()` function:

```javascript
// below is a special syntax using ES6 arrow functions with one argument:
// <function name> = async <single argument> => {}
handleOnSubmit = async event => {
  event.preventDefault();
};
```

Make sure that whenever you are calling a function that takes an event, or any function that is called in response to a browser event ( like a user pushing a button or typing in an input text box ) that you call `event.preventDefault();` to prevent the browser's default response to the event, since instead we will be handling this event in our `handleOnSubmit` function.

You will also notice that we are preemptively adding the `async` keyword to our function because we know we will need to execute our `bid()` function in our contract via web3, which returns a Promise.

Let's now add the code to execute our contract's `bid()` function inside the `handleOnSubmit()` function after `event.preventDefault();`:

```javascript
try {
    const accounts = await web3.eth.getAccounts();
    await contract.methods.bid().send({
        from: accounts[0],
        value: web3.utils.toWei(this.state.bidAmount, "ether")
    });

    // reset state
    this.setState({
        bidAmount: 0
    });
} catch (err) {
    console.log("An Error occurred: " + err);
}
```

You will notice that we are using the `send()` function instead of the `call` function on our `bid()` method, this is because any updates to the blockchain, like updating the storage variables in a contract, which we are doing here, needs to send a transaction that must be confirmed through mining. This is also why we need to pass in the `gas` attribute because all transactions require a mining fee to be processed.

All transactions also must originate from an account and be signed by that account, which is why we pass in the `from` attribute with it set to the first account returned from the `web3.eth.getAccounts()` function, which should be our first account in MetaMask, since we have MetaMask installed.

We also have to transform our input bid amount, which is in ether to Wei, since this is what the `value` attribute on the `send()` function accepts. We can use the `web3.utils.toWei()` function

```javascript
web3.utils.toWei(this.state.bidAmount, "ether");
```

The entire code block is surrounded by a `try {} catch() {}` block because if any errors are thrown while trying to call `contract.methods.bid().send()` we want to know about them. In a real application you should actually let the user know when an error has occurred, instead of just logging the error to the console, like we did: `console.log("An Error occured: " + err);`

Your bid.js should now look like this:

```javascript
import React, { Component } from "react";
import { Form, Input, Button } from "semantic-ui-react";

import web3 from "ethereum/web3";
import contract from "ethereum/contract";
import Layout from "components/Layout";

class Bid extends Component {
  state = {
    bidAmount: 0
  };

  handleOnSubmit = async event => {
    event.preventDefault();

    try {
      const accounts = await web3.eth.getAccounts();
      console.log(this.state.bidAmount);
      await contract.methods.bid().send({
        from: accounts[0],
        value: web3.utils.toWei(this.state.bidAmount, "ether")
      });

      // reset state
      this.setState({
        bidAmount: 0
      });
    } catch (err) {
      console.log("An Error occured: " + err);
    }
  };

  render() {
    return (
      <Layout>
        <h3>Place Bid</h3>
        <Form onSubmit={this.handleOnSubmit}>
          <Form.Field required>
            <Input
              label="Bid Amount in Ether"
              type="number"
              icon="money"
              value={this.state.bidAmount}
              onChange={event =>
                this.setState({ bidAmount: event.target.value })
              }
            />
          </Form.Field>
          <Button type="submit">Place Bid</Button>
        </Form>
      </Layout>
    );
  }
}

export default Bid;
```

Let's now go back the browser and test our `Place Bid` button.

Make sure you have `npm start` running then navigate to http://localhost:3000/bid. Next.js should auto rebuild your project, so you do **not** need to stop and restart the server

Try to place a bid through the form we created. When you click the `Place Bid` button you should have to confirm the transaction with MetaMask. Notice that the value in MetaMask option should match the bid amount you entered.

![MetaMask Value](https://i.imgur.com/ItwCfUA.png)

* **Try not to bid too much ether, maybe 1 or 2 ether at most, else you could run out of ether in your account.** If your ether balance gets too low you can always go back to the [Rinkeby Faucet](https://github.com/TaraTritt/dapp-starter/wiki/DApp-Tutorial#rinkeby-ethereum-faucet) and get more with a different social media account then what you previously used

Click `Submit` to sign the transaction, which will be broadcasted to the network and eventually mined into a block to be added to the blockchain.

* If you see this error below in your browser's console, make sure your MetaMask account is unlocked:

`An Error occured: Error: No "from" address specified in neither the given options, nor the default options.`

* If you see this error below in MetaMask, you may need to redeploy your contract if it has already ended, otherwise your transaction to the bid function will fail.

`Gas limit is set dangerously high. Approving this transaction is likely to fail`

* While developing your DApp you may see this error again while trying to submit a transaction through MetaMask. MetaMask displays this message, because it has the ability to simulate the execution of the function you are trying to call and if it simulates that the function execution fails, due to any number of reasons (i.e. maybe you do not meet the conditions to fulfill a require statement, like in our auction contract: `require(msg.value > highestBid)`), then it will display this error. Check your code if you think that it should succeed to make sure you are meeting all the conditions to call that function.

Try to submite another bid, except this time try to `Reject` the transaction, you should see an error in the console that we caught with our try catch block. Similar to the error below:

`An Error occured: Error: Returned error: Error: MetaMask Tx Signature: User denied transaction signature. at t.<anonymous> (chrome-extension://nkbihfbeogaeaoehlefnkodbefgpgknn/scripts/background.js:1:37292)`

## The End

We have now created a working bid page that actually utilizes MetaMask and interacts with our contract on the Rinkeby Network. It is still very rudimentary because we are missing:

* Our `endAuction()` and `withdraw()` functions from our auction smart contract
* Navigation to our pages, like our new bid page
* Better feedback to our users for errors and successes

If you want examples of how you can extend this tutorial, see this [Discount Note Auction DApp](https://github.com/TaraTritt/dn-auction-dapp) that was built on top of this starter repo.

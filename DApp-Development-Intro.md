# Intro

This is intended as an overview of DApp development and avoids giving specific implementation details. 

See the instructions on the homepage of this [repo](https://github.com/TaraTritt/dapp-starter#getting-started) for specific commands and code samples. 

*This repo only details one way of building a DApp, but it is definitely not the only way, nor are we prescribing this to be the best way. The Ethereum Development world is in a constant state of change and these steps could very well change*

>DApp, or decentralized application, is an application that leverages blockchain technology. For this application we are using a Solidity smart contract in the backend and React for the frontend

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

*During the deployment phase you probably used a web3 instance with some provider as well in order to deploy your contract, but in this step we are referring to the provider for your application*

## Define Web3 Contract Instance for App
Once an instance for your contract has been succesfully deployed, you have to let Web3 know which instance of your contract it should call. 

## Call Contract via Web3 in App 
Using Web3, write code that allows your users to interact with your contract and display your contract's storage data in your app. 

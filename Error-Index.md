## MetaMask
`Transaction nonce is too low`

Open MetaMask and select a different network from the top left hand corner. Then switch back to your desired network, for example Rinkeby Test Net. [Found here](https://github.com/MetaMask/metamask-extension/issues/1569)
___

`Gas limit is set dangerously high. Approving this transaction is likely to fail`

While developing your DApp you may see this error while trying to submit a transaction through MetaMask. MetaMask displays this message, because it has the ability to simulate the execution of the function you are trying to call and if it simulates that the function execution fails, due to any number of reasons (i.e. maybe you do not meet the conditions to fulfill a `require` statement), then it will display this error. Check your code if you think that it should succeed to make sure you are meeting all the conditions to call that function. 

## ethereum/deploy.js
` UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 1): Error: The contract code couldn't be stored, please check your gas limit.`

Increase the `<gasLimit>` in ethereum/deploy.js, but stop to consider why your contract may be using so much gas
```javascript  
  .deploy({ data: compiledContract.bytecode })
    .send({ gas: "<gasLimit>", from: accounts[0] });
```
___
`UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 1): Error: Transaction was not mined within 50 blocks, please make sure your transaction was properly sent. Be aware that it might still be mined!`

Try running the deploy.js again, the network may be congested. This is known to be an intermittent issue with [web3.js](https://github.com/ethereum/web3.js/issues/1102)
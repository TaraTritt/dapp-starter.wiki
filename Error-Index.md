## MetaMask
> Transaction nonce is too low

Open MetaMask and select a different network from the top left hand corner. Then switch back to your desired network, for example Rinkeby Test Net. [Found here](https://github.com/MetaMask/metamask-extension/issues/1569)

## ethereum/deploy.js
> UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 1): Error: The contract code couldn't be stored, please check your gas limit.

Increase the `<gasLimit>` in ethereum/deploy.js, but stop to consider why your contract may be using so much gas
```javascript  
  .deploy({ data: compiledContract.bytecode })
    .send({ gas: "<gasLimit>", from: accounts[0] });
```
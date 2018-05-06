# Getting started

Launch a local testnet
```js
 geth --dev console
```
Examine account 0
```js
> eth.accounts[0]
"0xe0c23f050745988088ebfe006d8e7c2092cbf9c3"
```

There are a lot of ETH in account 0
```js
> eth.getBalance(eth.accounts[0])
1.15792089237316195423570985008687907853269984665640564039457584007913129639927e+77
> web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")
1.15792089237316195423570985008687907853269984665640564039457584007913129639927e+59
```

ETH balances are stored as BigNumber objects. We can create these using the BigNumber constructor
```js
> new BigNumber('115792089237316195423570985008687907853269984665640564038223584007913129639927')
1.15792089237316195423570985008687907853269984665640564038223584007913129639927e+77
```

There is no account 1, but we can create one with a password 1234
```js
> eth.accounts[1]
undefined
> personal.newAccount("1234")
"0xbe861f4c4d9b2c800e5a6066ca497c1d82a3efb8"
```
We now have two accounts
```js
> eth.accounts
["0xe0c23f050745988088ebfe006d8e7c2092cbf9c3", "0xbe861f4c4d9b2c800e5a6066ca497c1d82a3efb8"]
```

Let's send 1234 ETH to account 1
```js
> var tx = eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1], value: web3.toWei(1234, "ether")})
INFO [05-05|19:55:31] Submitted transaction                    fullhash=0x8904f6132fc30b71f7f5d55f8c5b1452ecd96fe380034775672e1cda2e6b24e2 recipient=0xbe861F4C4d9b2C800e5A6066Ca497C1d82A3EfB8
undefined
> INFO [05-05|19:55:31] Commit new mining work                   number=1 txs=1 uncles=0 elapsed=505.64µs
INFO [05-05|19:55:31] Successfully sealed new block            number=1 hash=92b9e5…e9118e
INFO [05-05|19:55:31] 🔨 mined potential block                  number=1 hash=92b9e5…e9118e
INFO [05-05|19:55:31] Commit new mining work                   number=2 txs=0 uncles=0 elapsed=727.775µs
WARN [05-05|19:55:31] Block sealing failed                     err="waiting for transactions"
```

The transaction hash is returned
```js
> tx
"0x8904f6132fc30b71f7f5d55f8c5b1452ecd96fe380034775672e1cda2e6b24e2"
```
Let's get the transaction details
```js
> eth.getTransaction(tx)
{
  blockHash: "0x92b9e54872bddd2433de085863d5e35476744c872a284c769c8f9368eee9118e",
  blockNumber: 1,
  from: "0xe0c23f050745988088ebfe006d8e7c2092cbf9c3",
  gas: 90000,
  gasPrice: 1,
  hash: "0x8904f6132fc30b71f7f5d55f8c5b1452ecd96fe380034775672e1cda2e6b24e2",
  input: "0x",
  nonce: 0,
  r: "0x83809d7514595c0be5c76e6c36baf6e434429357b58aa91f97afc621122ab8d2",
  s: "0x45416658e92d285a655f3cf2502a4e999fd0cc7bb2f6416050656005d4fa9e26",
  to: "0xbe861f4c4d9b2c800e5a6066ca497c1d82a3efb8",
  transactionIndex: 0,
  v: "0xa96",
  value: 1.234e+21
}
> 
```
Digression: let's look at the nonce definition from https://github.com/ethereumbook/ethereumbook/blob/develop/glossary.asciidoc

> **Nonce** 
>
> In cryptography, the term nonce is used to refer to a value that can only be used once. There are two types of nonce used in Ethereum.
> * Account nonce - It’s simply the transaction count of an account.
> * Proof of work nonce - The random value in a block that was used to get the proof of work satisfied (depending on the difficulty at the time).

We can't send transaction from the second account as we haven't unlocked it yet.
```js
> var tx1 = eth.sendTransaction({from: eth.accounts[1], to: eth.accounts[0], value: web3.toWei(1, "ether")})
Error: authentication needed: password or unlock
    at web3.js:3143:20
    at web3.js:6347:15
    at web3.js:5081:36
    at <anonymous>:1:11
```

Let's unlock it.
```js
> personal.unlockAccount(eth.accounts[1], "1234")
true
```

It works now
```js
> var tx1 = eth.sendTransaction({from: eth.accounts[1], to: eth.accounts[0], value: web3.toWei(1, "ether")})
INFO [05-06|10:28:16] Submitted transaction                    fullhash=0xf33e50e5edffe2f47e2a44282548e59dc7630a79f561e0ff29b0c6d5dd040f23 recipient=0x1c8be987ba6304e50ed20DeCF99beAF5cE7aAcEd
undefined
> INFO [05-06|10:28:16] Commit new mining work                   number=7 txs=1 uncles=0 elapsed=525.099µs
INFO [05-06|10:28:16] Successfully sealed new block            number=7 hash=7868fe…b8a644
INFO [05-06|10:28:16] 🔗 block reached canonical chain          number=2 hash=e32d9d…c5a381
INFO [05-06|10:28:16] 🔨 mined potential block                  number=7 hash=7868fe…b8a644
INFO [05-06|10:28:16] Commit new mining work                   number=8 txs=0 uncles=0 elapsed=678.292µs
WARN [05-06|10:28:16] Block sealing failed                     err="waiting for transactions"
```

# Working with smart contracts

### Smart contract
```js
// Minimum compiler version
pragma solidity ^0.4.22;

// ----------------------------------------------------------------------------
// Simple Example 2
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


// ----------------------------------------------------------------------------
// Simple Example 2
// ----------------------------------------------------------------------------
contract SimpleExampleWithOneConstructorArgument {

    uint public variable1;

    event FunctionCalled(string message, uint variable1);

    constructor(uint _variable1) public {
        variable1 = _variable1;
    }

    function setVariable1(uint _variable1) public {
        variable1 = _variable1;
        emit FunctionCalled("setVariable1", variable1);
    }

    function getVariable1() public view returns (uint) {
        return variable1;
    }
}
```

### Remix
Put the smart contract into https://remix.ethereum.org

Obtain the following WEB3DEPLOY js code from: Compile => detail => WEB3DEPLOY
```js
var _variable1 = /* var of type uint256 here */ ;
var simpleexamplewithoneconstructorargumentContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"_variable1","type":"uint256"}],"name":"setVariable1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getVariable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"variable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[{"name":"_variable1","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"message","type":"string"},{"indexed":false,"name":"variable1","type":"uint256"}],"name":"FunctionCalled","type":"event"}]);
var simpleexamplewithoneconstructorargument = simpleexamplewithoneconstructorargumentContract.new(
   _variable1,
   {
     from: web3.eth.accounts[0], 
     data: '0x608060405234801561001057600080fd5b506040516020806101e08339810180604052810190808051906020019092919050505080600081905550506101968061004a6000396000f300608060405260043610610057576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff1680637de7beaa1461005c578063a4ff778d14610089578063c4ceb0f2146100b4575b600080fd5b34801561006857600080fd5b50610087600480360381019080803590602001909291905050506100df565b005b34801561009557600080fd5b5061009e61015b565b6040518082815260200191505060405180910390f35b3480156100c057600080fd5b506100c9610164565b6040518082815260200191505060405180910390f35b806000819055507fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e660005460405180806020018381526020018281038252600c8152602001807f7365745661726961626c653100000000000000000000000000000000000000008152506020019250505060405180910390a150565b60008054905090565b600054815600a165627a7a7230582095960169b7c2f7812ade83857363c051a9d7df9ca20f39a7cfe775572b0b11040029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

Copy this into an editor and replace ```_variable1 = /* var of type uint256 here */ ;``` with ```_variable1 = "999";```

Now, copy the code into the Geth JS console and it's mined instantly.
```js
INFO [05-06|11:24:10] Submitted contract creation              fullhash=0xfac28f63864b9ca7531fbe069e12362dd6c75a715e8684761ab2a96bdad03f2e contract=0x063680778650D59DB32659F20C8696f33becDc6A
null [object Object]
INFO [05-06|11:24:10] Commit new mining work                   number=10 txs=1 uncles=0 elapsed=548.136µs
INFO [05-06|11:24:10] Successfully sealed new block            number=10 hash=21e50f…506ec4
INFO [05-06|11:24:10] 🔗 block reached canonical chain          number=5  hash=ed8b18…b34795
INFO [05-06|11:24:10] 🔨 mined potential block                  number=10 hash=21e50f…506ec4
INFO [05-06|11:24:10] Commit new mining work                   number=11 txs=0 uncles=0 elapsed=387.552µs
WARN [05-06|11:24:10] Block sealing failed                     err="waiting for transactions"
undefined
> null [object Object]
Contract mined! address: 0x51fb1b25b54d01e4e052577a4134301c586edad6 transactionHash: 0x1683eea3187db67d3b840fa79f2c3a087c89502faefaeb9c1f5922cc2b28ebc2
null [object Object]
Contract mined! address: 0x063680778650d59db32659f20c8696f33becdc6a transactionHash: 0xfac28f63864b9ca7531fbe069e12362dd6c75a715e8684761ab2a96bdad03f2e
```
Examine the deployed contract
```js
> simpleexamplewithoneconstructorargument
{
  abi: [{
      constant: false,
      inputs: [{...}],
      name: "setVariable1",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: true,
      inputs: [],
      name: "getVariable1",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: true,
      inputs: [],
      name: "variable1",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      inputs: [{...}],
      payable: false,
      stateMutability: "nonpayable",
      type: "constructor"
  }, {
      anonymous: false,
      inputs: [{...}, {...}],
      name: "FunctionCalled",
      type: "event"
  }],
  address: "0x063680778650d59db32659f20c8696f33becdc6a",
  transactionHash: "0xfac28f63864b9ca7531fbe069e12362dd6c75a715e8684761ab2a96bdad03f2e",
  FunctionCalled: function(),
  allEvents: function(),
  getVariable1: function(),
  setVariable1: function(),
  variable1: function()
}
```

Examine the transaction details
```js
> eth.getTransaction("0xfac28f63864b9ca7531fbe069e12362dd6c75a715e8684761ab2a96bdad03f2e")
{
  blockHash: "0x21e50f289c7af2156020d6b3e827187af667d3c2ade4e69446fb3b8733506ec4",
  blockNumber: 10,
  from: "0x1c8be987ba6304e50ed20decf99beaf5ce7aaced",
  gas: 4700000,
  gasPrice: 1,
  hash: "0xfac28f63864b9ca7531fbe069e12362dd6c75a715e8684761ab2a96bdad03f2e",
  input: "0x608060405234801561001057600080fd5b506040516020806101e08339810180604052810190808051906020019092919050505080600081905550506101968061004a6000396000f300608060405260043610610057576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff1680637de7beaa1461005c578063a4ff778d14610089578063c4ceb0f2146100b4575b600080fd5b34801561006857600080fd5b50610087600480360381019080803590602001909291905050506100df565b005b34801561009557600080fd5b5061009e61015b565b6040518082815260200191505060405180910390f35b3480156100c057600080fd5b506100c9610164565b6040518082815260200191505060405180910390f35b806000819055507fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e660005460405180806020018381526020018281038252600c8152602001807f7365745661726961626c653100000000000000000000000000000000000000008152506020019250505060405180910390a150565b60008054905090565b600054815600a165627a7a7230582095960169b7c2f7812ade83857363c051a9d7df9ca20f39a7cfe775572b0b1104002900000000000000000000000000000000000000000000000000000000000003e7",
  nonce: 8,
  r: "0x68cbcefa8f8d2efbb6f881cde63bf1793d4221c78912a0ea6cd6c51b84e1ca75",
  s: "0x475d63744211043a5a39016f13a25a8f603124d9106958ec6be403001117a673",
  to: null,
  transactionIndex: 0,
  v: "0xa96",
  value: 0
}
```
Note the "3e7" at the end of the input is just the 999 we specified for ```_variable1```， because ```3E7 = (3 × 16²) + (14 × 16¹) + (7 × 16⁰) = 999```

We can also check this using ```web3.toDecimal()```:

```js
> web3.toDecimal('0x3e7')
999
```

We can get and set variable1 by calling the functions inside the contract.

```js
> simpleexamplewithoneconstructorargument.getVariable1()
999
> simpleexamplewithoneconstructorargument.setVariable1(888, {from: eth.accounts[0]})
INFO [05-06|11:31:00] Submitted transaction                    fullhash=0x40bce16a6eb10e4d8e021bd8c7eb85833c106d5b3a01111d9425753fc1c6461e recipient=0x063680778650D59DB32659F20C8696f33becDc6A
"0x40bce16a6eb10e4d8e021bd8c7eb85833c106d5b3a01111d9425753fc1c6461e"
> INFO [05-06|11:31:00] Commit new mining work                   number=11 txs=1 uncles=0 elapsed=433.345µs
INFO [05-06|11:31:00] Successfully sealed new block            number=11 hash=d19395…9f48e5
INFO [05-06|11:31:00] 🔗 block reached canonical chain          number=6  hash=108e1a…29d186
INFO [05-06|11:31:00] 🔨 mined potential block                  number=11 hash=d19395…9f48e5
INFO [05-06|11:31:00] Commit new mining work                   number=12 txs=0 uncles=0 elapsed=541.892µs
WARN [05-06|11:31:00] Block sealing failed                     err="waiting for transactions"
> simpleexamplewithoneconstructorargument.getVariable1()
888
> simpleexamplewithoneconstructorargument.variable1()
888
```

# Libraries
Only works with solidity 0.4.19

Remix => settings => select 0.4.19
```js
// Minimum compiler version
pragma solidity ^0.4.19;

// ----------------------------------------------------------------------------
// Simple Example 3
//
// Enjoy.
//
// (c) BokkyPooBah / Bok Consulting Pty Ltd 2018. The MIT Licence.
// ----------------------------------------------------------------------------


library SimpleLibrary {
    struct Data {
        uint variable1;
    }
    
    function set(Data storage self, uint _variable1) public {
        self.variable1 = _variable1;
    }
    function addOne(Data storage self) public {
        self.variable1++;
    }
    function minusOne(Data storage self) public {
        self.variable1--;
    }
}


// ----------------------------------------------------------------------------
// Simple Example 3
// ----------------------------------------------------------------------------
contract SimpleExampleWithLibrary {
    using SimpleLibrary for SimpleLibrary.Data;

    SimpleLibrary.Data data;

    event FunctionCalled(string message, uint variable1);

    function SimpleExampleWithLibrary() public {
        data.set(123);
    }

    function setVariable1(uint _variable1) public {
        data.set(_variable1);
        FunctionCalled("setVariable1", _variable1);
    }

    function addOne() public {
        data.addOne();
    }
    function minusOne() public {
        data.minusOne();
    }
    function getVariable1() public view returns (uint) {
        return data.variable1;
    }
}
```

In remix, just deploy the contract directly and the library is automatically linked.

Let's try to deploy it in geth.

REMIX => simplelibrary => details => WEB3DEPLOY
```js
var simplelibraryContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"self","type":"SimpleLibrary.Data storage"},{"name":"_variable1","type":"uint256"}],"name":"set","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"self","type":"SimpleLibrary.Data storage"}],"name":"minusOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"self","type":"SimpleLibrary.Data storage"}],"name":"addOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"}]);
var simplelibrary = simplelibraryContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x6060604052341561000f57600080fd5b61010b8061001e6000396000f3006060604052600436106053576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff168063b29357c2146058578063dd65da4b146077578063eef70f2814608d575b600080fd5b6075600480803590602001909190803590602001909190505060a3565b005b608b600480803590602001909190505060b0565b005b60a1600480803590602001909190505060c8565b005b8082600001819055505050565b80600001600081548092919060019003919050555050565b8060000160008154809291906001019190505550505600a165627a7a723058203ec5c765bd868957815f3e3b614bc28300241b271e382dac98fde6d4a223376b0029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

Paste into Geth console to deploy the library
```js
INFO [05-06|11:41:30] Submitted contract creation              fullhash=0x89fc8f483cba71848ed8487ffe78a323db51b0ff4fc07878970c1a65732411d8 contract=0x86eC82D14A63942Af27299B654C0C2eB0004eA81
null [object Object]
INFO [05-06|11:41:30] Commit new mining work                   number=12 txs=1 uncles=0 elapsed=363.594µs
INFO [05-06|11:41:30] Successfully sealed new block            number=12 hash=bc6961…aa8391
INFO [05-06|11:41:30] 🔗 block reached canonical chain          number=7  hash=7868fe…b8a644
INFO [05-06|11:41:30] 🔨 mined potential block                  number=12 hash=bc6961…aa8391
undefined
> INFO [05-06|11:41:30] Commit new mining work                   number=13 txs=0 uncles=0 elapsed=503.557µs
WARN [05-06|11:41:30] Block sealing failed                     err="waiting for transactions"
null [object Object]
Contract mined! address: 0x86ec82d14a63942af27299b654c0c2eb0004ea81 transactionHash: 0x89fc8f483cba71848ed8487ffe78a323db51b0ff4fc07878970c1a65732411d8
```

Deploy the contract SimpleExampleWithLibrary

REMIX => SimpleExampleWithLibrary => details => WEB3DEPLOY

```js
var simpleexamplewithlibraryContract = web3.eth.contract([{"constant":false,"inputs":[],"name":"addOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[],"name":"minusOne","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_variable1","type":"uint256"}],"name":"setVariable1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getVariable1","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"message","type":"string"},{"indexed":false,"name":"variable1","type":"uint256"}],"name":"FunctionCalled","type":"event"}]);
var simpleexamplewithlibrary = simpleexamplewithlibraryContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x6060604052341561000f57600080fd5b600073__browser/ballot.sol:SimpleLibrary______63b29357c29091607b6040518363ffffffff167c0100000000000000000000000000000000000000000000000000000000028152600401808381526020018281526020019250505060006040518083038186803b151561008557600080fd5b6102c65a03f4151561009657600080fd5b505050610317806100a86000396000f300606060405260043610610062576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff1680636057d3ee146100675780636622d2741461007c5780637de7beaa14610091578063a4ff778d146100b4575b600080fd5b341561007257600080fd5b61007a6100dd565b005b341561008757600080fd5b61008f610160565b005b341561009c57600080fd5b6100b260048080359060200190919050506101e3565b005b34156100bf57600080fd5b6100c76102df565b6040518082815260200191505060405180910390f35b600073__browser/ballot.sol:SimpleLibrary______63eef70f2890916040518263ffffffff167c01000000000000000000000000000000000000000000000000000000000281526004018082815260200191505060006040518083038186803b151561014a57600080fd5b6102c65a03f4151561015b57600080fd5b505050565b600073__browser/ballot.sol:SimpleLibrary______63dd65da4b90916040518263ffffffff167c01000000000000000000000000000000000000000000000000000000000281526004018082815260200191505060006040518083038186803b15156101cd57600080fd5b6102c65a03f415156101de57600080fd5b505050565b600073__browser/ballot.sol:SimpleLibrary______63b29357c29091836040518363ffffffff167c0100000000000000000000000000000000000000000000000000000000028152600401808381526020018281526020019250505060006040518083038186803b151561025857600080fd5b6102c65a03f4151561026957600080fd5b5050507fade72444179210bb82da9544edba4160a55c3ad14bad44204883e13ee543c5e68160405180806020018381526020018281038252600c8152602001807f7365745661726961626c653100000000000000000000000000000000000000008152506020019250505060405180910390a150565b600080600001549050905600a165627a7a72305820c756bb90c199e8f789e3dc28e36ac566ef37105085c5cd1c2f730ac769a1f5510029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

Replace ```__browser/ballot.sol:SimpleLibrary______``` with the contract address ```86ec82d14a63942af27299b654c0c2eb0004ea81``` and run it in geth.

```js
INFO [05-06|11:46:36] Submitted contract creation              fullhash=0x83f5a89b29030e135aeaadab136b84ecbe7dfa9652c117969996637d89b309d6 contract=0xf12ac6bBe160B6175d31D9f23353461197CAb8C7
null [object Object]
INFO [05-06|11:46:36] Commit new mining work                   number=13 txs=1 uncles=0 elapsed=695.785µs
INFO [05-06|11:46:36] Successfully sealed new block            number=13 hash=9a5e48…d8ca38
INFO [05-06|11:46:36] 🔗 block reached canonical chain          number=8  hash=b767e0…2db798
INFO [05-06|11:46:36] 🔨 mined potential block                  number=13 hash=9a5e48…d8ca38
undefined
> INFO [05-06|11:46:36] Commit new mining work                   number=14 txs=0 uncles=0 elapsed=754.964µs
WARN [05-06|11:46:36] Block sealing failed                     err="waiting for transactions"
null [object Object]
Contract mined! address: 0xf12ac6bbe160b6175d31d9f23353461197cab8c7 transactionHash: 0x83f5a89b29030e135aeaadab136b84ecbe7dfa9652c117969996637d89b309d6
```

Success!
```js
> simpleexamplewithlibrary
{
  abi: [{
      constant: false,
      inputs: [],
      name: "addOne",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: false,
      inputs: [],
      name: "minusOne",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}],
      name: "setVariable1",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: true,
      inputs: [],
      name: "getVariable1",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      inputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "constructor"
  }, {
      anonymous: false,
      inputs: [{...}, {...}],
      name: "FunctionCalled",
      type: "event"
  }],
  address: "0xf12ac6bbe160b6175d31d9f23353461197cab8c7",
  transactionHash: "0x83f5a89b29030e135aeaadab136b84ecbe7dfa9652c117969996637d89b309d6",
  FunctionCalled: function(),
  addOne: function(),
  allEvents: function(),
  getVariable1: function(),
  minusOne: function(),
  setVariable1: function()
```

We can now interact with the contract in geth
```js
// set the variable1 to 999
> simpleexamplewithlibrary.setVariable1(999, {from: eth.accounts[0]})
INFO [05-06|11:54:12] Submitted transaction                    fullhash=0x64bfdd9f832f233b939a613e0100597b7a8916b550d9b0b2095758b8e4944792 recipient=0xf12ac6bBe160B6175d31D9f23353461197CAb8C7
"0x64bfdd9f832f233b939a613e0100597b7a8916b550d9b0b2095758b8e4944792"
> INFO [05-06|11:54:12] Commit new mining work                   number=17 txs=1 uncles=0 elapsed=453.127µs
INFO [05-06|11:54:12] Successfully sealed new block            number=17 hash=919882…190b30
INFO [05-06|11:54:12] 🔗 block reached canonical chain          number=12 hash=bc6961…aa8391
INFO [05-06|11:54:12] 🔨 mined potential block                  number=17 hash=919882…190b30
INFO [05-06|11:54:12] Commit new mining work                   number=18 txs=0 uncles=0 elapsed=423.113µs
WARN [05-06|11:54:12] Block sealing failed                     err="waiting for transactions"

// Check it is now 999
> simpleexamplewithlibrary.getVariable1()
999

// Add one, expect the value to be 1000
> simpleexamplewithlibrary.addOne({from: eth.accounts[0]})
INFO [05-06|11:54:21] Submitted transaction                    fullhash=0x9a6d1088def4733380807af3cc196db61a7fae02ca67e0295cb472cae697fcfd recipient=0xf12ac6bBe160B6175d31D9f23353461197CAb8C7
"0x9a6d1088def4733380807af3cc196db61a7fae02ca67e0295cb472cae697fcfd"
> INFO [05-06|11:54:21] Commit new mining work                   number=18 txs=1 uncles=0 elapsed=672.331µs
INFO [05-06|11:54:21] Successfully sealed new block            number=18 hash=a9db36…fc18d7
INFO [05-06|11:54:21] 🔗 block reached canonical chain          number=13 hash=9a5e48…d8ca38
INFO [05-06|11:54:21] 🔨 mined potential block                  number=18 hash=a9db36…fc18d7
INFO [05-06|11:54:21] Commit new mining work                   number=19 txs=0 uncles=0 elapsed=654.596µs
WARN [05-06|11:54:21] Block sealing failed                     err="waiting for transactions"

// It's indeed 1000
> simpleexamplewithlibrary.getVariable1()
1000

// Try minus one
> simpleexamplewithlibrary.minusOne({from: eth.accounts[0]})
INFO [05-06|11:54:32] Submitted transaction                    fullhash=0x16d175a6519242bde93fffbc627b7b97268be9b95f843eab664dd2548ee0702d recipient=0xf12ac6bBe160B6175d31D9f23353461197CAb8C7
"0x16d175a6519242bde93fffbc627b7b97268be9b95f843eab664dd2548ee0702d"
> INFO [05-06|11:54:32] Commit new mining work                   number=19 txs=1 uncles=0 elapsed=383.667µs
INFO [05-06|11:54:32] Successfully sealed new block            number=19 hash=a34064…22fab7
INFO [05-06|11:54:32] 🔗 block reached canonical chain          number=14 hash=988082…d8f15d
INFO [05-06|11:54:32] 🔨 mined potential block                  number=19 hash=a34064…22fab7
INFO [05-06|11:54:32] Commit new mining work                   number=20 txs=0 uncles=0 elapsed=457.3µs
WARN [05-06|11:54:32] Block sealing failed                     err="waiting for transactions"
> simpleexamplewithlibrary.getVariable1()
999

// Try minus one again
> simpleexamplewithlibrary.minusOne({from: eth.accounts[0]})
INFO [05-06|11:54:37] Submitted transaction                    fullhash=0xcb9e9fe49e0b0afe8071c0e95f5749156c6959ba009c9e98a42d302e67767aa6 recipient=0xf12ac6bBe160B6175d31D9f23353461197CAb8C7
"0xcb9e9fe49e0b0afe8071c0e95f5749156c6959ba009c9e98a42d302e67767aa6"
> INFO [05-06|11:54:37] Commit new mining work                   number=20 txs=1 uncles=0 elapsed=350.079µs
INFO [05-06|11:54:37] Successfully sealed new block            number=20 hash=fe7ae0…2cd431
INFO [05-06|11:54:37] 🔗 block reached canonical chain          number=15 hash=42c30a…0f154c
INFO [05-06|11:54:37] 🔨 mined potential block                  number=20 hash=fe7ae0…2cd431
INFO [05-06|11:54:37] Commit new mining work                   number=21 txs=0 uncles=0 elapsed=390.243µs
WARN [05-06|11:54:37] Block sealing failed                     err="waiting for transactions"
> simpleexamplewithlibrary.getVariable1()
998
``` 



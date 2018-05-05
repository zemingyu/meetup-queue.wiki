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
Digression: let's look at the some definitions from https://github.com/ethereumbook/ethereumbook/blob/develop/glossary.asciidoc

> **Nonce** 
>
> In cryptography, the term nonce is used to refer to a value that can only be used once. There are two types of nonce used in Ethereum.
> * Account nonce - It’s simply the transaction count of an account.
> * Proof of work nonce - The random value in a block that was used to get the proof of work satisfied (depending on the difficulty at the time).





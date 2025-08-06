# Self-made-blockchain

Run blockchain:

```shell
$ python blockchain.py
* Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

To mine a block search in your browser:


```shell
http://localhost:5000/mine

```

To add a Transaction to the blockchain(from windows terminal):

```shell
 curl -X POST -H "Content-Type: application/json" -d "{\"sender\": \"aSenderAccount\", \"recipient\": \"someone-other-address\", \"amount\": 5}" http://localhost:5000/transactions/new
```
To see all blockchain

```shell
http://localhost:5000/chain
```

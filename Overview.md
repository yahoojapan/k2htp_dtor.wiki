# Overview [![To Japanese](../wiki/images/en.png)](Overview_jpn)
Here is an overview of K2HTPDTOR.

The following figure shows a model in which K2HTPDOTR transfers a transaction that operated [K2HASH](https://github.com/yahoojapan/k2hash/) data to another host using [CHMPX](https://github.com/yahoojapan/chmpx/) and creates a copy of K2HASH data.

![Overview](../wiki/images/k2htpdtor_overview.png)

The flow of transaction transfer in the above figure is explained.

1. The application program changes the K2HASH data.
2. The K2HASH library generates the operation of K2HASH data as transaction data and hand it over to K2HTPDTOR.
3. K2HTPDTOR sends transaction data to the CHMPX program (server node) via the CHMPX program (slave node).
4. The CHMPX program (server node) receives the transaction data and passes that data to K2HTPDTORSVR.
5. K2HTPDTORSVR manipulates transaction data indicated by K2HASH, and K2HASH can be copied.


In this example, K2HASH data is being copied using the K2HTPDTORSVR program(this is general receive-only program provided by K2HTPDTOR).

The K2HTPDTOR program (shared library) can filter transactions and can output archive data of K2HASH data from transactions.  
These are set by the configuration of K2HTPDTOR.  
The K2HTPDTORSVR program can also output archive data of K2HASH data from a transaction, activate the specified external programs, deliver the transaction data to them, and re-transfer using CHMPX.  
CHMPX is used for transfer of transaction data.  
CHMPX enables multiplexing, broadcasting, and selective transfer of communications for transfer.

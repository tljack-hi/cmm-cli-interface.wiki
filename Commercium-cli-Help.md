# Commercium-cli Help

## Addressindex

Function|Status|Short Description
---------------------|------|---------------------------------------------------
[getaddressbalance](#getaddressbalance)||Returns the balance for an address(es) (requires addressindex to be enabled).
[getaddressdeltas](#getaddressdeltas)||Returns all changes for an address (requires addressindex to be enabled).
[getaddressmempool](#getaddressmempool)||Returns all mempool deltas for an address (requires addressindex to be enabled).
[getaddresstxids](#getaddresstxids)||Returns the txids for an address(es) (requires addressindex to be enabled).
[getaddressutxos](#getaddressutxos)||Returns all unspent outputs for an address (requires addressindex to be enabled).


## Blockchain

Function|Status|Short Description
---------------------|------|---------------------------------------------------
[getbestblockhash](#getbestblockhash)||Returns the hash of the best (tip) block in the longest block chain.
[getblock](#getblock)||Returns block details given the block height or block hash.
[getblockchaininfo](#getblockchaininfo)||Returns an object containing various state info regarding block chain processing.|
[getblockcount](#getblockcount)||Returns the number of blocks in the best valid block chain.
[getblockhash](#getblockhash)||Returns hash of block in best-block-chain at index provided.
[getblockheader](#getblockheader)||Returns either serialized, hex-encoded data or object with the information for blockheader
[getchaintips](#getchaintips)||Return information about all known tips in the block tree, including the main chain as well as orphaned branches.
[getdifficulty](#getdifficulty)||Returns the proof-of-work difficulty as a multiple of the minimum difficulty.
[getmempoolinfo](#getmempoolinfo)||Returns details on the active state of the TX memory pool.
[getrawmempool](#getrawmempool)||Returns all transaction ids in memory pool as a json array of string transaction ids.
[getspentinfo](#getspentinfo)||Returns the txid and index where an output is spent.
[gettxout](#gettxout)||Returns details about an unspent transaction output.
[gettxoutproof](#gettxoutproof)||Returns a hex-encoded proof that "txid" was included in a block.
[gettxoutsetinfo](#gettxoutsetinfo)||Returns statistics about the unspent transaction output set.
[verifychain](#verifychain)||Verifies blockchain database.
[verifytxoutproof](#verifytxoutproof)||Verifies that a proof points to a transaction in a block, returning the transaction it commits to and throwing an RPC error if the block is not in our best chain

## Commercium
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[checkbudgets](#checkbudgets)||Initiates a budget check cycle manually
[createmasternodekey](#createmasternodekey)||Create a new masternode private key
[getbudgetinfo](#getbudgetinfo)||Show current masternode budgets.
[getbudgetprojection](#getbudgetprojection)||Show the projection of which proposals will be paid the next cycle
[getbudgetvotes](#getbudgetvotes)||Print vote information for a budget proposal
[getmasternodecount](#getmasternodecount)||Get masternode count values
[getmasternodeoutputs](#getmasternodeoutputs)||Print all masternode transaction outputs
[getmasternodescores](#getmasternodescores)||Print list of winning masternode by score
[getmasternodestatus](#getmasternodestatus)||Print masternode status
[getmasternodewinners](#getmasternodewinners)||Print the masternode winners for the last n blocks
[getnextsuperblock](#getnextsuperblock)||Print the next super block height
[getpoolinfo](#getpoolinfo)||Returns anonymous pool-related information
[listmasternodeconf](#listmasternodeconf)||Print masternode.conf in JSON format
[listmasternodes](#listmasternodes)||Get a ranked list of masternodes
masternode|Deprecated|Set of commands to execute masternode related actions
[masternodeconnect](#masternodeconnect)||Attempts to connect to specified masternode address
[masternodecurrent](#masternodecurrent)||Get current masternode winner
[masternodedebug](#masternodedebug)||Print masternode status
mnbudget|Deprecated|Vote or show current budgets
[mnbudgetrawvote](#mnbudgetrawvote)||Compile and relay a proposal vote with provided external signature instead of signing vote internally
[mnbudgetvote](#mnbudgetvote)||Vote on a budget proposal
[mnfinalbudget](#mnfinalbudget)||Vote or show current budgets
[mnsync](#mnsync)||Returns the sync status or resets sync.
obfuscation|Obsolete|Obfuscation is not supported any more. User Zerocoin
[preparebudget](#preparebudget)||Prepare proposal for network by signing and creating tx
[spork](#spork)||show' to show all current spork settings, active to show which sporks are active
[startalias](#startalias)||Attempts to start an alias
[startmasternode](#startmasternode)||Attempts to start one or more masternode(s)
[submitbudget](#submitbudget)||Submit proposal to the network

## Control
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[getalldata](#getalldata)||Returns all data about the account.
[getinfo](#getinfo)||Returns an object containing various state information.
[help](#help)||List all commands, or get help for a specified command.
[stop](#stop)||Stop the commerciumd daemon.

## Disclosure
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[z_getpaymentdisclosure](#z_getpaymentdisclosure)||Generate a payment disclosure for a given joinsplit output.
[z_validatepaymentdisclosure](#z_validatepaymentdisclosure)||Validates a payment disclosure.

## Generating
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[generate](#generate)||Mine blocks immediately (before the RPC call returns)
[getgenerate](#getgenerate)||Return if the server is set to generate coins or not. The default is false.
[setgenerate](#setgenerate)||Set 'generate' true or false to turn generation on or off.


## Mining
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[getblocksubsidy](#getblocksubsidy)||Returns block subsidy reward, taking into account the mining slow start and the founders reward, of block at index provided.
[getblocktemplate](#getblocktemplate)||If the request parameters include a 'mode' key, that is used to explicitly select between the default 'template' request or a 'proposal'.
[getlocalsolps](#getlocalsolps)||Returns the average local solutions per second since this node was started.
[getmininginfo](#getmininginfo)||Returns a json object containing mining-related information.
getnetworkhashps|Deprecated|Use getnetworksolps.
[getnetworksolps](#getnetworksolps)||Returns the estimated network solutions per second based on the last n blocks.
[prioritisetransaction](#prioritisetransaction)||Accepts the transaction into mined blocks at a higher (or lower) priority
[submitblock](#submitblock)||Attempts to submit new block to network.


## Network
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[addnode](#addnode)||Attempts add or remove a node from the addnode list.                                                                                                     
[clearbanned](#clearbanned)||Clear all banned IPs.                                                                                                                            
[disconnectnode](#disconnectnode)||Immediately disconnects from the specified node.                                                                                           
[getaddednodeinfo](#getaddednodeinfo)||Returns information about the given added node, or all added nodes
[getconnectioncount](#getconnectioncount)||Returns the number of connections to other nodes.
[getdeprecationinfo](#getdeprecationinfo)||Returns an object containing current version and deprecation block height. Applicable only on mainnet.
[getnettotals](#getnettotals)||Returns information about network traffic, including bytes in, bytes out, and current time.
[getnetworkinfo](#getnetworkinfo)||Returns an object containing various state info regarding P2P networking.
[getpeerinfo](#getpeerinfo)||Returns data about each connected network node as a json array of objects.
[listbanned](#listbanned)||List all banned IPs/Subnets.
[ping](#ping)||Requests that a ping be sent to all other nodes, to measure ping time.
[setban](#setban)||Attempts add or remove a IP/Subnet from the banned list.


## Rawtransactions
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[createrawtransaction](#createrawtransaction)||Create a transaction spending the given inputs and sending to the given addresses.
[decoderawtransaction](#decoderawtransaction)||Return a JSON object representing the serialized, hex-encoded transaction.
[decodescript](#decodescript)||Decode a hex-encoded script.
[fundrawtransaction](#fundrawtransaction)||Add inputs to a transaction until it has enough in value to meet its out value.
[getrawtransaction](#getrawtransaction)||Return the raw transaction data.
[sendrawtransaction](#sendrawtransaction)||Submits raw transaction (serialized, hex-encoded) to local node and network.
[signrawtransaction](#signrawtransaction)||Sign inputs for raw transaction (serialized, hex-encoded).

## Util
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[createmultisig](#createmultisig)||Creates a multi-signature address with n signature of m keys required.
[estimatefee](#estimatefee)||Estimates the approximate fee per kilobyte
[estimatepriority](#estimatepriority)||Estimates the approximate priority
[validateaddress](#validateaddress)||Return information about the given Commercium address.
[verifymessage](#verifymessage)||Verify a signed message
[z_validateaddress](#z_validateaddress)||Return information about the given z address.


## Wallet
Function|Status|Short Description
---------------------|------|---------------------------------------------------
[addmultisigaddress](#addmultisigaddress)||Add a nrequired-to-sign multisignature address to the wallet.
[backupwallet](#backupwallet)||Safely copies wallet.dat to destination filename
[dumpprivkey](#dumpprivkey)||Reveals the private key corresponding to 't-addr'.
[dumpwallet](#dumpwallet)||Dumps taddr wallet keys in a human-readable format.  Overwriting an existing file is not permitted.
[encryptwallet](#encryptwallet)||Encrypts the wallet with 'passphrase'.
getaccount|Deprecated|Returns the account associated with the given address.
getaccountaddress|Deprecated|Returns the account associated with the given address.
getaddressesbyaccount|Deprecated|Returns the list of addresses for the given account.
[getbalance](#getbalance)||Returns the server's total available balance.
[getnewaddress](#getnewaddress)||Returns a new Commercium address for receiving payments.
[getrawchangeaddress](#getrawchangeaddress)||Returns a new Commercium address, for receiving change. This is for use with raw transactions, NOT normal use.
getreceivedbyaccount|Deprecated|Returns the total amount received by addresses with <account> in transactions with at least [minconf] confirmations.
[getreceivedbyaddress](#getreceivedbyaddress)||Returns the total amount received by the given Commercium address in transactions with at least minconf confirmations.
[gettransaction](#gettransaction)||Get detailed information about in-wallet transaction.
[getunconfirmedbalance](#getunconfirmedbalance)||Returns the server's total unconfirmed balance
[getwalletinfo](#getwalletinfo)||Returns an object containing various wallet state information.
[importaddress](#importaddress)||Adds an address or script (in hex) that can be watched as if it were in your wallet but cannot be used to spend.
[importprivkey](#importprivkey)||Adds a private key (as returned by dumpprivkey) to your wallet.
[importwallet](#importwallet)||Imports taddr keys from a wallet dump file (see dumpwallet).
[keypoolrefill](#keypoolrefill)||Fills the keypool.
listaccounts|Deprecated|Returns Object that has account names as keys, account balances as values.
[listaddressgroupings](#listaddressgroupings)||Lists groups of addresses which have had their common ownership made public by common use as inputs or as the resulting change in past transactions.
[listlockunspent](#listlockunspent)||Returns list of temporarily unspendable outputs. See the lockunspent call to lock and unlock transactions for spendi
listreceivedbyaccount|Deprecated|List balances by account.
[listreceivedbyaddress](#listreceivedbyaddress)||List balances by receiving address.
[listsinceblock](#listsinceblock)||Get all transactions in blocks since block [blockhash], or all transactions if omitted
[listtransactions](#listtransactions)||Returns up to 'count' most recent transactions skipping the first 'from' transactions for account 'account'.
[listunspent](#listunspent)||Returns array of unspent transaction outputs with between minconf and maxconf (inclusive) confirmations.
[lockunspent](#lockunspent)||Updates list of temporarily unspendable outputs.
move|Deprecated|Move a specified amount from one account in your wallet to another.
sendfrom|Deprecated|Use sendtoaddress.
[sendmany](#sendmany)||Send multiple times. Amounts are decimal numbers with at most 8 digits of precision.
[sendtoaddress](#sendtoaddress)||Send an amount to a given address. The amount is a real and is rounded to the nearest 0.00000001
setaccount|Deprecated|Sets the account associated with the given address.
[settxfee](#settxfee)||Set the transaction fee per kB.
[signmessage](#signmessage)||Sign a message with the private key of an address.
[z_exportkey](#z_exportkey)||Reveals the zkey corresponding to 'zaddr'. Then the z_importkey can be used with this output.
[z_exportviewingkey](#z_exportviewingkey)||Reveals the viewing key corresponding to 'zaddr'. Then the z_importviewingkey can be used with this output.
[z_exportwallet](#z_exportwallet)||Exports all wallet keys, for taddr and zaddr, in a human-readable format.  Overwriting an existing file is not permitted.
[z_getbalance](#z_getbalance)||Returns the balance of a taddr or zaddr belonging to the node's wallet.
[z_getnewaddress](#z_getnewaddress)||Returns a new shielded address for receiving payments.
[z_getoperationresult](#z_getoperationresult)||Retrieve the result and status of an operation which has finished, and then remove the operation from memory.
[z_getoperationstatus](#z_getoperationstatus)||Get operation status and any associated result or error data.  The operation will remain in memory.
[z_gettotalbalance](#z_gettotalbalance)||Return the total value of funds stored in the node's wallet.
[z_importkey](#z_importkey)||Adds a zkey (as returned by z_exportkey) to your wallet.
[z_importviewingkey](#z_importviewingkey)||Adds a viewing key (as returned by z_exportviewingkey) to your wallet.
[z_importwallet](#z_importwallet)||Imports taddr and zaddr keys from a wallet export file (see z_exportwallet).
[z_listaddresses](#z_listaddresses)||Returns the list of Sprout and Sapling shielded addresses belonging to the wallet.
[z_listoperationids](#z_listoperationids)||Returns the list of operation ids currently known to the wallet.
[z_listreceivedbyaddress](#z_listreceivedbyaddress)||Return a list of amounts received by a zaddr belonging to the node's wallet.
[z_listunspent](#z_listunspent)||Returns array of unspent shielded notes with between minconf and maxconf (inclusive) confirmations.
[z_mergetoaddress](#z_mergetoaddress)||Merge multiple UTXOs and notes into a single UTXO or note.  Coinbase UTXOs are ignored; use `z_shieldcoinbase` to combine those into a single note.
[z_sendmany](#z_sendmany)||Send multiple times. Amounts are decimal numbers with at most 8 digits of precision.
[z_shieldcoinbase](#z_shieldcoinbase)||Shield transparent coinbase funds by sending to a shielded zaddr.  
[zcbenchmark](#zcbenchmark)||Runs a benchmark of the selected type samplecount times, returning the running times of each sample.
zcrawjoinsplit|Deprecated|Splices a joinsplit into rawtx. Inputs are unilaterally confidential.
zcrawkeygen|Deprecated|Generate a zcaddr which can send and receive confidential values.
zcrawreceive|Deprecated|Decrypts encryptednote and checks if the coin commitments are in the blockchain as indicated by the "exists" result.
zcsamplejoinsplit|Deprecated|Perform a joinsplit and return the JSDescription.


<hr>


## Addressindex

<hr>


### getaddressbalance

**Usage:** getaddressbalance {"addresses": ["caddr", ...]}

**Description:** Returns the balance for an address(es) (requires addressindex to be enabled).

**Arguments:**<br/>
```
{
  "addresses"
    [
      "address"  (string) The base58check encoded address
      ,...
    ]
}
```

**Result:**<br/>
```
{
  "balance"  (string) The current balance in satoshis
  "received"  (string) The total number of satoshis received (including change)
}
```
Error Code:
```
error code: -5
error message:
Invalid address
```

**Examples:**<br/>

$ `./commercium-cli getaddressbalance '{"addresses": ["CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa"]}'`
```
error code: -5
error message:
No information available for address
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddressbalance", "params": [{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}] }' -H 'content-type: text/plain;' http://127.0.0.1:2029/`

<hr>

### getaddressdeltas

**Usage:** getaddressdeltas {"addresses": ["taddr", ...], ("start": n), ("end": n), ("chainInfo": true|false)}

**Description:** Returns all changes for an address (requires addressindex to be enabled).

Returns information about all changes to the given transparent addresses within the given (inclusive)

block height range, default is the full blockchain.

WARNING: getaddressdeltas is disabled.<br/>
To enable it, restart zcashd with the following command line options:<br/>
-experimentalfeatures and -insightexplorer or:<br/>
-experimentalfeatures and -lightwalletd<br/>

Alternatively add these two lines to the commercium.conf file:

experimentalfeatures=1<br/>
insightexplorer=1<br/>

or:

experimentalfeatures=1<br/>
lightwalletd=1<br/>

**Arguments:**<br/>
```
{
  "addresses"
    [
      "address"  (string) The base58check encoded address
      ,...
    ]
  "start" (number) The start block height
  "end" (number) The end block height
  "chainInfo" (boolean) Include chain info in results, only applies if start and end specified
}
```

**Result:**<br/>
```
[
  {
    "satoshis"  (number) The difference of satoshis
    "txid"  (string) The related txid
    "index"  (number) The related input or output index
    "height"  (number) The block height
    "address"  (string) The base58check encoded address
  }
]
```

**Examples:**<br/>
$ `./commercium-cli getaddressdeltas '{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}'`
```
error code: -5
error message:
Invalid address
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddressdeltas", "params": [{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getaddressmempool

**Usage:** getaddressmempool {"addresses": ["caddr", ...]}

**Description:** Returns all mempool deltas for an address (requires addressindex to be enabled).

**Arguments:**<br/>
```
{
  "addresses"
    [
      "address"  (string) The base58check encoded address
      ,...
    ]
}
```

**Result:**<br/>
```
[
  {
    "address"  (string) The base58check encoded address
    "txid"  (string) The related txid
    "index"  (number) The related input or output index
    "satoshis"  (number) The difference of satoshis
    "timestamp"  (number) The time the transaction entered the mempool (seconds)
    "prevtxid"  (string) The previous txid (if spending)
    "prevout"  (string) The previous transaction output index (if spending)
  }
]
```

**Examples:**<br/>
$ `./commercium-cli getaddressmempool '{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}'`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddressmempool", "params": [{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getaddresstxids

**Usage:** getaddresstxids {"addresses": ["caddr", ...], ("start": n), ("end": n)}

**Description:** Returns the txids for an address(es) (requires addressindex to be enabled).

Returns the txids for given transparent addresses within the given (inclusive) block height range, default is the full blockchain.

**Arguments:**<br/>
```
{
  "addresses"
    [
      "address"  (string) The base58check encoded address
      ,...
    ]
  "start" (number) The start block height
  "end" (number) The end block height
}
```

**Result:**<br/>
```
[
  "transactionid"  (string) The transaction id
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli getaddresstxids '{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}'`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddresstxids", "params": [{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getaddressutxos

**Usage:** getaddressutxos {"addresses": ["taddr", ...], ("chainInfo": true|false)}

**Description:** Returns all unspent outputs for an address (requires addressindex to be enabled).

**Arguments:**<br/>
```
{
  "addresses"
    [
      "address"  (string) The base58check encoded address
      ,...
    ],
  "chainInfo"  (boolean) Include chain info with results
}
```

**Result:**<br/>
```
[
  {
    "address"  (string) The address base58check encoded
    "txid"  (string) The output txid
    "height"  (number) The block height
    "outputIndex"  (number) The output index
    "script"  (strin) The script hex encoded
    "satoshis"  (number) The number of satoshis of the output
  }
]
```

**Examples:**<br/>
$ `./commercium-cli getaddressutxos '{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}'`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddressutxos", "params": [{"addresses": ["12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX"]}] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

## Blockchain

<hr>

### getbestblockhash

**Usage:** getbestblockhash

**Description:** Returns the hash of the best (tip) block in the longest block chain.

**Result:**<br/>
"hex"      (string) the block hash hex encoded

**Examples:**<br/>
$ `./commercium-cli getbestblockhash`
```
00000054594a835f07306cddde1164899600b243c7e02e90c82fa3bdf9600fe0
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getbestblockhash", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2029/`

<hr>

### getblock

**Usage:** getblock "hash|height" ( verbosity )

**Description:** 

**Arguments:**<br/>
```
1. "hash|height"          (string, required) The block hash or height
2. verbosity              (numeric, optional, default=1) 0 for hex encoded data, 1 for a json object, and 2 for json object with transaction data
```

If verbosity is 0, returns a string that is serialized, hex-encoded data for the block.<br/>
If verbosity is 1, returns an Object with information about the block.<br/>
If verbosity is 2, returns an Object with information about the block and information about each transaction.<br/>

**Result:**<br/>
Result (for verbosity = 0):<br/>
"data"             (string) A string that is serialized, hex-encoded data for the block.

Result (for verbosity = 1):<br/>
```
{
  "hash" : "hash",       (string) the block hash (same as provided hash)
  "confirmations" : n,   (numeric) The number of confirmations, or -1 if the block is not on the main chain
  "size" : n,            (numeric) The block size
  "height" : n,          (numeric) The block height or index (same as provided height)
  "version" : n,         (numeric) The block version
  "merkleroot" : "xxxx", (string) The merkle root
  "finalsaplingroot" : "xxxx", (string) The root of the Sapling commitment tree after applying this block
  "tx" : [               (array of string) The transaction ids
     "transactionid"     (string) The transaction id
     ,...
  ],
  "time" : ttt,          (numeric) The block time in seconds since epoch (Jan 1 1970 GMT)
  "nonce" : n,           (numeric) The nonce
  "bits" : "1d00ffff",   (string) The bits
  "difficulty" : x.xxx,  (numeric) The difficulty
  "previousblockhash" : "hash",  (string) The hash of the previous block
  "nextblockhash" : "hash"       (string) The hash of the next block
}
```

Result (for verbosity = 2):<br/>
```
{
  ...,                     Same output as verbosity = 1.
  "tx" : [               (array of Objects) The transactions in the format of the getrawtransaction RPC. Different from verbosity = 1 "tx" result.
         ,...
  ],
  ,...                     Same output as verbosity = 1.
}
```

**Examples:**<br/>
Get by hash:<br/>
$ `./commercium-cli getblock "00000054594a835f07306cddde1164899600b243c7e02e90c82fa3bdf9600fe0" 0`
```
04000000a64201704d3bab42ee9daf551db17d35fad09bd3c279f06895ada04ddd000000171b876bd814256d3756dd61b1b2abc7a5ea1b8f5239ff6855bdf7c3f9eefe58fbe7c3ca05cd4e69917c7430f1f6072a3690674dc7cc6990a8889d5ec75db01ee355dd5f8b4b011e8100017ec4132600000000000000000000000000000000000000000000000000fd400500f56b19cfd4dcfed1ab614f11720d7753205b59f806ea6efd0451aacaddfea91da2d92c3e88b716564e0477c3e2bd204951ce2de737196dc481da367505bb15664ca6433b0523dc44c1f57ab7cc2d5a7850edff02bf0b70b4cbed8d6e2ee2537b9d1adcc6ab56da8949c6b4f42dad0fdfae4dd87b20ed23b26f24f96c5c18ef36e12594cc8736703378d0f6bd42ebc93c07e33621d2ddd156caeff503a4e8bc69896d61226f1b1a0370d1c34805206a3802805d2364398cc08118b2f503fef1d016840fb73835222aa1b8bf6959840e6e4c05710dfafcd44b1d24c99186ce618d59785737bdda9a404ee1f2674db7c6784a624065a6dae49018be8e07be038a794b12708b00c8ce224ca3e6b59098945d36b14a61019b5e45ae391622b9b583ea22567df0b10e2ebd2d4b869cfe79c9d4206b6e1e82caa87a732c33c383c1639a3f416ba2c372309c1c695378b06f6f033aeeacba9587f9025a64699174c79d7eaf37bcdb0bae1fc47393baa3f11bb307871be7194ddebb571c0651ee2aba183ad7795ac48fa4b5cb2df800d90cfd2b5d1610f12b2b357f8b242a4bfb1b522bbe5ee5ec279ca13de709f33f1342863b3d584a8677de7cc81767414b908c30d2fdcc8907f94a44e4a737bf7d1562485d8cada25821e2ce25648d6bb91bdf6a1d3e03944cc2656f6edaa6099170573f2874d032545b92f443050f54faaf6b2fa9bb0230a528ce78322c71d9bd69540aadc832ae67cda5dc967ff1d4ec034c64df19ac0af13d5bf817d527c0aee8a758e0246f6ab9bdd6023438dbc0d96fc53f82a013b8dcf33f3209f0db09eb08435ebe56fe7d05fef090a6d263f4b52820763397199c6386efe88d53632005553d309e9957604db5c71140eb6d6a9cd3e1f490a123635ee1cdda743ce6ee19532bb7b650b8e8fbf2c68201d6d1b60f0277868b01a6e36a804537a748d47628b5d7c579bf6c9c94441ce604b0c609d187ed2e26ed774ef425f93e7768360cf48626f04c36ed65f86138ed2d2da480a9da159b25360fd1d8d41f91671133908b1ff10165766c34c9054896c4d5515131ba0f213e536f7dd744811accdc10c156d0eec6c7e8cf2ba4061ccb86e6af8e595d9f1dde03e6621dd3d51459636525ced63dd1b7bb841941d11aff48ea07dfbad6156f9458adb1920d37eb750a334a762395338d4f7444efc15a2d16a1acd87d860e631889ecec25a5d7192626a9648689d57d374ac90ab655724e4a08ae7c27e79b3eca754a333ad2f4e8202483b59a1d79753c9723efe3b23b89328ab87b830b4069db684551dd5bdaf187e6e3262ef94db8b3f31112ce278d9dec8109df311ab424a61dee7611f05d40e256586366f4cb9665969fd7583e29dff45cd7097dd065c85ca6e945a593aa1173f8458b46a99f568f09ddd89511c913939a010193772d79e0b346060ab04bc58735973b7271f208c58bb9cab1ed76906d539d0f424b32ed64b829ca3f027e21fdb7e4a6a6ea67a422d3b932629c42c16fd1f30f4ab03819fd88b768400f974464f185c328783993cda0b1f7b52a66f8ad1612a1ad6da2972ceb49cb55550140ff6f4a5ddee539112e0b4b2ad0a651814268a01e4e6e029f78f8105d13b821992f53343cfbcf52366815a4b8da095eb6a00b2578e741587741a1105123b370fee4faeadb6c781aeba60f02480f01fb5c46398ac088d614edb268f91af6e617e40f4d5deaf5b339d85bd0fee3fddadd433228c5d513298f31912194410e75bd313b5bd705021a67baee17fca293f748421ee16d182a34c234cbef3d2b4fbd3fa0aff1587c7458b5df1e595cf99dafce46f8fc208b6eae37adde652da2cf343172827f1b306dbd07e7bbec9e81b9c2a8b63d47bb4341835cd3d7010400008085202f89010000000000000000000000000000000000000000000000000000000000000000ffffffff1b03ad4b0f04e355dd5f0800000000000000007a706f6f6c2e636100ffffffff030095ba0a000000001976a914ae407c3414ff79f9fc01f8614269af46badac78d88ac000000000000000017a91400000000000000000000000000000000000000008700ef1c0d000000001976a9142d8c8aed2d832e0cf06e6c08dc95080ebc8bec9588ac00000000000000000000000000000000000000
```

$ `./commercium-cli getblock "00000054594a835f07306cddde1164899600b243c7e02e90c82fa3bdf9600fe0" 1`
```
{
  "hash": "00000054594a835f07306cddde1164899600b243c7e02e90c82fa3bdf9600fe0",
  "confirmations": 7,
  "size": 1685,
  "height": 1002413,
  "version": 4,
  "merkleroot": "58feeef9c3f7bd5568ff39528f1beaa5c7abb2b161dd56376d2514d86b871b17",
  "finalsaplingroot": "1eb05dc75e9d88a89069ccc74d6790362a07f6f130747c91694ecd05cac3e7fb",
  "tx": [
    "58feeef9c3f7bd5568ff39528f1beaa5c7abb2b161dd56376d2514d86b871b17"
  ],
  "time": 1608340963,
  "nonce": "000000000000000000000000000000000000000000000000002613c47e010081",
  "solution": "00f56b19cfd4dcfed1ab614f11720d7753205b59f806ea6efd0451aacaddfea91da2d92c3e88b716564e0477c3e2bd204951ce2de737196dc481da367505bb15664ca6433b0523dc44c1f57ab7cc2d5a7850edff02bf0b70b4cbed8d6e2ee2537b9d1adcc6ab56da8949c6b4f42dad0fdfae4dd87b20ed23b26f24f96c5c18ef36e12594cc8736703378d0f6bd42ebc93c07e33621d2ddd156caeff503a4e8bc69896d61226f1b1a0370d1c34805206a3802805d2364398cc08118b2f503fef1d016840fb73835222aa1b8bf6959840e6e4c05710dfafcd44b1d24c99186ce618d59785737bdda9a404ee1f2674db7c6784a624065a6dae49018be8e07be038a794b12708b00c8ce224ca3e6b59098945d36b14a61019b5e45ae391622b9b583ea22567df0b10e2ebd2d4b869cfe79c9d4206b6e1e82caa87a732c33c383c1639a3f416ba2c372309c1c695378b06f6f033aeeacba9587f9025a64699174c79d7eaf37bcdb0bae1fc47393baa3f11bb307871be7194ddebb571c0651ee2aba183ad7795ac48fa4b5cb2df800d90cfd2b5d1610f12b2b357f8b242a4bfb1b522bbe5ee5ec279ca13de709f33f1342863b3d584a8677de7cc81767414b908c30d2fdcc8907f94a44e4a737bf7d1562485d8cada25821e2ce25648d6bb91bdf6a1d3e03944cc2656f6edaa6099170573f2874d032545b92f443050f54faaf6b2fa9bb0230a528ce78322c71d9bd69540aadc832ae67cda5dc967ff1d4ec034c64df19ac0af13d5bf817d527c0aee8a758e0246f6ab9bdd6023438dbc0d96fc53f82a013b8dcf33f3209f0db09eb08435ebe56fe7d05fef090a6d263f4b52820763397199c6386efe88d53632005553d309e9957604db5c71140eb6d6a9cd3e1f490a123635ee1cdda743ce6ee19532bb7b650b8e8fbf2c68201d6d1b60f0277868b01a6e36a804537a748d47628b5d7c579bf6c9c94441ce604b0c609d187ed2e26ed774ef425f93e7768360cf48626f04c36ed65f86138ed2d2da480a9da159b25360fd1d8d41f91671133908b1ff10165766c34c9054896c4d5515131ba0f213e536f7dd744811accdc10c156d0eec6c7e8cf2ba4061ccb86e6af8e595d9f1dde03e6621dd3d51459636525ced63dd1b7bb841941d11aff48ea07dfbad6156f9458adb1920d37eb750a334a762395338d4f7444efc15a2d16a1acd87d860e631889ecec25a5d7192626a9648689d57d374ac90ab655724e4a08ae7c27e79b3eca754a333ad2f4e8202483b59a1d79753c9723efe3b23b89328ab87b830b4069db684551dd5bdaf187e6e3262ef94db8b3f31112ce278d9dec8109df311ab424a61dee7611f05d40e256586366f4cb9665969fd7583e29dff45cd7097dd065c85ca6e945a593aa1173f8458b46a99f568f09ddd89511c913939a010193772d79e0b346060ab04bc58735973b7271f208c58bb9cab1ed76906d539d0f424b32ed64b829ca3f027e21fdb7e4a6a6ea67a422d3b932629c42c16fd1f30f4ab03819fd88b768400f974464f185c328783993cda0b1f7b52a66f8ad1612a1ad6da2972ceb49cb55550140ff6f4a5ddee539112e0b4b2ad0a651814268a01e4e6e029f78f8105d13b821992f53343cfbcf52366815a4b8da095eb6a00b2578e741587741a1105123b370fee4faeadb6c781aeba60f02480f01fb5c46398ac088d614edb268f91af6e617e40f4d5deaf5b339d85bd0fee3fddadd433228c5d513298f31912194410e75bd313b5bd705021a67baee17fca293f748421ee16d182a34c234cbef3d2b4fbd3fa0aff1587c7458b5df1e595cf99dafce46f8fc208b6eae37adde652da2cf343172827f1b306dbd07e7bbec9e81b9c2a8b63d47bb4341835cd3d7",
  "bits": "1e014b8b",
  "difficulty": 1581.354603829161,
  "chainwork": "000000000000000000000000000000000000000000000000000016f0a8559a54",
  "anchor": "eee7888ead60ec0028380d48d8c5e58a552d8050b153dd18c83bd063095502aa",
  "valuePools": [
    {
      "id": "sprout",
      "monitored": true,
      "chainValue": 4870.90273817,
      "chainValueZat": 487090273817,
      "valueDelta": 0.00000000,
      "valueDeltaZat": 0
    },
    {
      "id": "sapling",
      "monitored": true,
      "chainValue": 673953.44242250,
      "chainValueZat": 67395344242250,
      "valueDelta": 0.00000000,
      "valueDeltaZat": 0
    }
  ],
  "previousblockhash": "000000dd4da0ad9568f079c2d39bd0fa357db11d55af9dee42ab3b4d700142a6",
  "nextblockhash": "0000001ac1b31acf28074d93700a00e50ed6479e17908e57dfd35d1a6d0d17d3"
}
```
$ `./commercium-cli getblock "00000054594a835f07306cddde1164899600b243c7e02e90c82fa3bdf9600fe0" 2`
```
{
  "hash": "00000054594a835f07306cddde1164899600b243c7e02e90c82fa3bdf9600fe0",
  "confirmations": 10,
  "size": 1685,
  "height": 1002413,
  "version": 4,
  "merkleroot": "58feeef9c3f7bd5568ff39528f1beaa5c7abb2b161dd56376d2514d86b871b17",
  "finalsaplingroot": "1eb05dc75e9d88a89069ccc74d6790362a07f6f130747c91694ecd05cac3e7fb",
  "tx": [
    {
      "txid": "58feeef9c3f7bd5568ff39528f1beaa5c7abb2b161dd56376d2514d86b871b17",
      "size": 197,
      "version": 4,
      "locktime": 0,
      "vin": [
        {
          "coinbase": "03ad4b0f04e355dd5f0800000000000000007a706f6f6c2e636100",
          "sequence": 4294967295
        }
      ],
      "vout": [
        {
          "value": 1.80000000,
          "valueZat": 180000000,
          "n": 0,
          "scriptPubKey": {
            "asm": "OP_DUP OP_HASH160 ae407c3414ff79f9fc01f8614269af46badac78d OP_EQUALVERIFY OP_CHECKSIG",
            "hex": "76a914ae407c3414ff79f9fc01f8614269af46badac78d88ac",
            "reqSigs": 1,
            "type": "pubkeyhash",
            "addresses": [
              "CYMFPvmhcLYNvvvNxEMPVNrmqTTATocvKp"
            ]
          }
        },
        {
          "value": 0.00000000,
          "valueZat": 0,
          "n": 1,
          "scriptPubKey": {
            "asm": "OP_HASH160 0000000000000000000000000000000000000000 OP_EQUAL",
            "hex": "a914000000000000000000000000000000000000000087",
            "reqSigs": 1,
            "type": "scripthash",
            "addresses": [
              "MXEmDYChDCdgi77RFPzFjPt86j97MwEZsu"
            ]
          }
        },
        {
          "value": 2.20000000,
          "valueZat": 220000000,
          "n": 2,
          "scriptPubKey": {
            "asm": "OP_DUP OP_HASH160 2d8c8aed2d832e0cf06e6c08dc95080ebc8bec95 OP_EQUALVERIFY OP_CHECKSIG",
            "hex": "76a9142d8c8aed2d832e0cf06e6c08dc95080ebc8bec9588ac",
            "reqSigs": 1,
            "type": "pubkeyhash",
            "addresses": [
              "CLcjLkUQ7WkEUnNWRW8r3gcsSm8GDLKcZF"
            ]
          }
        }
      ]
    }
  ],
  "time": 1608340963,
  "nonce": "000000000000000000000000000000000000000000000000002613c47e010081",
  "solution": "00f56b19cfd4dcfed1ab614f11720d7753205b59f806ea6efd0451aacaddfea91da2d92c3e88b716564e0477c3e2bd204951ce2de737196dc481da367505bb15664ca6433b0523dc44c1f57ab7cc2d5a7850edff02bf0b70b4cbed8d6e2ee2537b9d1adcc6ab56da8949c6b4f42dad0fdfae4dd87b20ed23b26f24f96c5c18ef36e12594cc8736703378d0f6bd42ebc93c07e33621d2ddd156caeff503a4e8bc69896d61226f1b1a0370d1c34805206a3802805d2364398cc08118b2f503fef1d016840fb73835222aa1b8bf6959840e6e4c05710dfafcd44b1d24c99186ce618d59785737bdda9a404ee1f2674db7c6784a624065a6dae49018be8e07be038a794b12708b00c8ce224ca3e6b59098945d36b14a61019b5e45ae391622b9b583ea22567df0b10e2ebd2d4b869cfe79c9d4206b6e1e82caa87a732c33c383c1639a3f416ba2c372309c1c695378b06f6f033aeeacba9587f9025a64699174c79d7eaf37bcdb0bae1fc47393baa3f11bb307871be7194ddebb571c0651ee2aba183ad7795ac48fa4b5cb2df800d90cfd2b5d1610f12b2b357f8b242a4bfb1b522bbe5ee5ec279ca13de709f33f1342863b3d584a8677de7cc81767414b908c30d2fdcc8907f94a44e4a737bf7d1562485d8cada25821e2ce25648d6bb91bdf6a1d3e03944cc2656f6edaa6099170573f2874d032545b92f443050f54faaf6b2fa9bb0230a528ce78322c71d9bd69540aadc832ae67cda5dc967ff1d4ec034c64df19ac0af13d5bf817d527c0aee8a758e0246f6ab9bdd6023438dbc0d96fc53f82a013b8dcf33f3209f0db09eb08435ebe56fe7d05fef090a6d263f4b52820763397199c6386efe88d53632005553d309e9957604db5c71140eb6d6a9cd3e1f490a123635ee1cdda743ce6ee19532bb7b650b8e8fbf2c68201d6d1b60f0277868b01a6e36a804537a748d47628b5d7c579bf6c9c94441ce604b0c609d187ed2e26ed774ef425f93e7768360cf48626f04c36ed65f86138ed2d2da480a9da159b25360fd1d8d41f91671133908b1ff10165766c34c9054896c4d5515131ba0f213e536f7dd744811accdc10c156d0eec6c7e8cf2ba4061ccb86e6af8e595d9f1dde03e6621dd3d51459636525ced63dd1b7bb841941d11aff48ea07dfbad6156f9458adb1920d37eb750a334a762395338d4f7444efc15a2d16a1acd87d860e631889ecec25a5d7192626a9648689d57d374ac90ab655724e4a08ae7c27e79b3eca754a333ad2f4e8202483b59a1d79753c9723efe3b23b89328ab87b830b4069db684551dd5bdaf187e6e3262ef94db8b3f31112ce278d9dec8109df311ab424a61dee7611f05d40e256586366f4cb9665969fd7583e29dff45cd7097dd065c85ca6e945a593aa1173f8458b46a99f568f09ddd89511c913939a010193772d79e0b346060ab04bc58735973b7271f208c58bb9cab1ed76906d539d0f424b32ed64b829ca3f027e21fdb7e4a6a6ea67a422d3b932629c42c16fd1f30f4ab03819fd88b768400f974464f185c328783993cda0b1f7b52a66f8ad1612a1ad6da2972ceb49cb55550140ff6f4a5ddee539112e0b4b2ad0a651814268a01e4e6e029f78f8105d13b821992f53343cfbcf52366815a4b8da095eb6a00b2578e741587741a1105123b370fee4faeadb6c781aeba60f02480f01fb5c46398ac088d614edb268f91af6e617e40f4d5deaf5b339d85bd0fee3fddadd433228c5d513298f31912194410e75bd313b5bd705021a67baee17fca293f748421ee16d182a34c234cbef3d2b4fbd3fa0aff1587c7458b5df1e595cf99dafce46f8fc208b6eae37adde652da2cf343172827f1b306dbd07e7bbec9e81b9c2a8b63d47bb4341835cd3d7",
  "bits": "1e014b8b",
  "difficulty": 1581.354603829161,
  "chainwork": "000000000000000000000000000000000000000000000000000016f0a8559a54",
  "anchor": "eee7888ead60ec0028380d48d8c5e58a552d8050b153dd18c83bd063095502aa",
  "valuePools": [
    {
      "id": "sprout",
      "monitored": true,
      "chainValue": 4870.90273817,
      "chainValueZat": 487090273817,
      "valueDelta": 0.00000000,
      "valueDeltaZat": 0
    },
    {
      "id": "sapling",
      "monitored": true,
      "chainValue": 673953.44242250,
      "chainValueZat": 67395344242250,
      "valueDelta": 0.00000000,
      "valueDeltaZat": 0
    }
  ],
  "previousblockhash": "000000dd4da0ad9568f079c2d39bd0fa357db11d55af9dee42ab3b4d700142a6",
  "nextblockhash": "0000001ac1b31acf28074d93700a00e50ed6479e17908e57dfd35d1a6d0d17d3"
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblock", "params": ["00000054594a835f07306cddde1164899600b243c7e02e90c82fa3bdf9600fe0"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

Get by block:<br/>
$ `./commercium-cli getblock 12800`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblock", "params": [12800] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getblockchaininfo

**Usage:** getblockchaininfo

**Description:** Returns an object containing various state info regarding block chain processing.

Note that when the chain tip is at the last block before a network upgrade activation,
consensus.chaintip != consensus.nextblock.

**Result:**<br/>
```
{
  "chain": "xxxx",        (string) current network name as defined in BIP70 (main, test, regtest)
  "blocks": xxxxxx,         (numeric) the current number of blocks processed in the server
  "headers": xxxxxx,        (numeric) the current number of headers we have validated
  "bestblockhash": "...", (string) the hash of the currently best block
  "difficulty": xxxxxx,     (numeric) the current difficulty
  "verificationprogress": xxxx, (numeric) estimate of verification progress [0..1]
  "chainwork": "xxxx"     (string) total amount of work in active chain, in hexadecimal
  "commitments": xxxxxx,    (numeric) the current number of note commitments in the commitment tree
  "softforks": [            (array) status of softforks in progress
     {
        "id": "xxxx",        (string) name of softfork
        "version": xx,         (numeric) block version
        "enforce": {           (object) progress toward enforcing the softfork rules for new-version blocks
           "status": xx,       (boolean) true if threshold reached
           "found": xx,        (numeric) number of blocks with the new version found
           "required": xx,     (numeric) number of blocks required to trigger
           "window": xx,       (numeric) maximum size of examined window of recent blocks
        },
        "reject": { ... }      (object) progress toward rejecting pre-softfork blocks (same fields as "enforce")
     }, ...
  ],
  "upgrades": {                (object) status of network upgrades
     "xxxx" : {                (string) branch ID of the upgrade
        "name": "xxxx",        (string) name of upgrade
        "activationheight": xxxxxx,  (numeric) block height of activation
        "status": "xxxx",      (string) status of upgrade
        "info": "xxxx",        (string) additional information about upgrade
     }, ...
  },
  "consensus": {               (object) branch IDs of the current and upcoming consensus rules
     "chaintip": "xxxxxxxx",   (string) branch ID used to validate the current chain tip
     "nextblock": "xxxxxxxx"   (string) branch ID that the next block will be validated under
  }
}
```

**Examples:**<br/>

$ `./commercium-cli getblockchaininfo`
```
{
  "chain": "main",
  "blocks": 1002423,
  "headers": 1002423,
  "bestblockhash": "0000013d3f552123f1dd29b8ad6d132d7b18bfa5fe0205bf33a198000d169f9d",
  "difficulty": 1512.002883922134,
  "verificationprogress": 0.9999994180633357,
  "chainwork": "000000000000000000000000000000000000000000000000000016f0afebf621",
  "pruned": false,
  "commitments": 18980,
  "valuePools": [
    {
      "id": "sprout",
      "monitored": true,
      "chainValue": 4870.90273817,
      "chainValueZat": 487090273817
    },
    {
      "id": "sapling",
      "monitored": true,
      "chainValue": 673949.04222250,
      "chainValueZat": 67394904222250
    }
  ],
  "softforks": [
    {
      "id": "bip34",
      "version": 2,
      "enforce": {
        "status": true,
        "found": 4000,
        "required": 750,
        "window": 4000
      },
      "reject": {
        "status": true,
        "found": 4000,
        "required": 950,
        "window": 4000
      }
    },
    {
      "id": "bip66",
      "version": 3,
      "enforce": {
        "status": true,
        "found": 4000,
        "required": 750,
        "window": 4000
      },
      "reject": {
        "status": true,
        "found": 4000,
        "required": 950,
        "window": 4000
      }
    },
    {
      "id": "bip65",
      "version": 4,
      "enforce": {
        "status": true,
        "found": 4000,
        "required": 750,
        "window": 4000
      },
      "reject": {
        "status": true,
        "found": 4000,
        "required": 950,
        "window": 4000
      }
    }
  ],
  "upgrades": {
    "5ba81b19": {
      "name": "Overwinter",
      "activationheight": 100,
      "status": "active",
      "info": "See https://z.cash/upgrade/overwinter.html for details."
    },
    "76b809bb": {
      "name": "Sapling",
      "activationheight": 100,
      "status": "active",
      "info": "See https://z.cash/upgrade/sapling.html for details."
    }
  },
  "consensus": {
    "chaintip": "76b809bb",
    "nextblock": "76b809bb"
  }
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblockchaininfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getblockcount

**Usage:** getblockcount

**Description:** Returns the number of blocks in the best valid block chain.

**Result:**<br/>
n    (numeric) The current block count

**Examples:**<br/>
$ `./commercium-cli getblockcount`
```
1002429
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblockcount", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`


<hr>

### getblockhash

**Usage:** getblockhash index

**Description:** Returns hash of block in best-block-chain at index provided.

**Arguments:**<br/>
```
1. index         (numeric, required) The block index
```

**Result:**<br/>
"hash"         (string) The block hash

**Examples:**<br/>
$ `./commercium-cli getblockhash 1000`
```
000003b79899bd064bc70917c3ee56aca23f256aaf3f087a2cc6074dee04eb60
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblockhash", "params": [1000] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getblockheader

Usage: getblockheader "hash" ( verbose )

**Description:** Returns either serialized, hex-encoded data or object with the information for blockheader

**Arguments:**<br/>
```
1. "hash"          (string, required) The block hash
2. verbose           (boolean, optional, default=true) true for a json object, false for the hex encoded data
```
If verbose is false, returns a string that is serialized, hex-encoded data for blockheader 'hash'.<br/>
If verbose is true, returns an Object with information about blockheader <hash>.


**Result:**<br/>
Result (for verbose = true):
```
{
  "hash" : "hash",     (string) the block hash (same as provided)
  "confirmations" : n,   (numeric) The number of confirmations, or -1 if the block is not on the main chain
  "height" : n,          (numeric) The block height or index
  "version" : n,         (numeric) The block version
  "merkleroot" : "xxxx", (string) The merkle root
  "finalsaplingroot" : "xxxx", (string) The root of the Sapling commitment tree after applying this block
  "time" : ttt,          (numeric) The block time in seconds since epoch (Jan 1 1970 GMT)
  "nonce" : n,           (numeric) The nonce
  "bits" : "1d00ffff", (string) The bits
  "difficulty" : x.xxx,  (numeric) The difficulty
  "previousblockhash" : "hash",  (string) The hash of the previous block
  "nextblockhash" : "hash"       (string) The hash of the next block
}
```

Result (for verbose=false):<br/>
"data"             (string) A string that is serialized, hex-encoded data for block 'hash'.

**Examples:**<br/>
$ `./commercium-cli getblockheader "000003b79899bd064bc70917c3ee56aca23f256aaf3f087a2cc6074dee04eb60" false`
```
0400000010c4787bcaf4dd9a82d6c9b18b3a44edc6f5d79ee64d1c2f696eb805c70f00007d845f77fded71ce81150ccf5480f59369d1ef6c80dfe72831ef455988f0d0a6d2cf1c77296d109aef97ba17386fa13c1baee2c42d4f42c257ca49c4d661bd20c8e1395c0683191e10000000000000008000003c0000000000000300000000000000000000000000fd4005002890eb47ef08d1824988808544ec5630a45aedb90743ccee7a983873258fbb5c9ffa81df4a8ffeaba8186c754015349501ee27449434cf47628d8a7725e12307d9a767908f75fd5da25a999f9f42d0f3db2c3506bfe79cf3209b7d20e126c94ee26899d3efbd459a1928bc9d02cb28f0785f85f356bff09267a4f6309d0a760b620d02b9284ab3c0c8ceedd86b46645e1f1d3ada45491d124fc6dcd086caca72f4b1ec7d332b44016d9e8358298e936c5aa193b231fff644601894f316af1b484ad777f1582df2779453e743962f7da11a0e87c59c2f34cd0ff818c3e02ea4ec91012053fe802dcfb200552adfcb72d654d97ab79fc1829117340a08e2ce2491d7868352d077013469d0ca7dca9ea2004502b7bcddd78694f45b25c157526335db8b71036e2e67a636bc37f06ff6e567020647d6ea6746b3627e4c35533319b8118fcea495df35551e11b046192a7d012a794f958edfed0e2901169c21334da4d83cc5d81d2651da8995de2f295583dc27b3d41586dd96994a0ec2ea6c9eb0695587bfc3094c186c7b05f839ecc422bd2bb8559dd67deea364352bc776425df455bf1202d275af38920d513ab260bf4163a7d0f526a8365e0ca4afd3d6ac7853c1cd71b5ebe23afab89e78eebb04f1f477e90a3ff9dc5d8646f6bf9165978a6e111e1aa42b438ad851a9fa414292dddff5b24653930ef5013baa687d080f0f5fc65267cb96c72669e4f99bfd25e5ef72b6a9c63bd2acb4397c2b7425c1c458d64a04cb5362d3c2e3bd5f63ab723261945fa82e9f752827600260c6a511f769b667735ae99e0e76fcf7c3b4029b8e5ab6092fcf65a901fb2d97f33d0f81fbbef01887f917fd8c3eba9577330880bc5d0eb11ad5c73b04ca25c746f6dafdea9d408598e9fbc6099e7fe422455ada9eaaa293676cd174568ad3290e3bfddaa962008d21147b58ebe13ee714ef6d5c2d9201b939830411606a470b106acb55b7f5fdc3f9c07dbe789a070b0c619a2a05b27e5ffb9b57f96df93c1704085ddf9e0f2aee7c029482a925d7c3e330f3215660cc331f3206d3bd63a99faa6331fcd1a2e2a484f4e407fd46bb15503d4e5d5cc2e3c5a59245bb79d6f558f3739c172a789b58f18efa23f3cbf4c091757d95873b306eca5a8fcc701ce3bf65af905779b5c49a32b0345a0f650104ebc8292475979505e3170c39a67f26a21d89761763ff6025895782567e22fe70b66a14ed4f7007cf081af98ede5b3a41e0dff354677cb769d3b35aa7300981cdc66383f843137181a40fbd68bd57deac432f048719d860cd9ebeb05e51a3b859f2808b9692811d121486886656ecebbf15e6ab0235d5b23b5938a43c1a2362712cfc256be64ee2b13cdd1156ee2319ee881ffb653d19d4ce7ef706b7552d444d263321790aea01908225da262da19c3d018a5d0d82b160006bef5d2a025743a48b2a8f34a5531e55c75da14ebad15b7f1633ef668352b8aefefaa461daeaf5168667f928b11a374746e7ad7733b76832b1f1c3a122ab635b5dd411f93e3136a13a792baaf28fb6652d5e1ae63883591fffdd8831530e27570414d2faf300559fc53db2622117d921ce0c94dba3b222539934b001f9401eb35832072519239e7921fdf5e6be33d8e3e29872fafa88024f4afd4d9955e56a1462f094dbc9612c281b5d4f32f83c42ac198331bd46452e544901e5c6de327d3e054dca4dafa4e41ff6ca88dd4edcdf4efa019a6c780ece10e3a9d4058f9572b64b69ce56a3a1455ee2b0154065647c855923a6143392e39d15faea6bbdfbd74ae1657d156df92f842fb4de832f99d977956d767d1b1d961fc3559938c09bd32d1b514c71f7cb99560140965d1340e6699dd4810422fd7eafda427bbc7204
```

$ `./commercium-cli getblockheader "000003b79899bd064bc70917c3ee56aca23f256aaf3f087a2cc6074dee04eb60"`
```
{
  "hash": "000003b79899bd064bc70917c3ee56aca23f256aaf3f087a2cc6074dee04eb60",
  "confirmations": 1001437,
  "height": 1000,
  "version": 4,
  "merkleroot": "a6d0f0885945ef3128e7df806cefd16993f58054cf0c1581ce71edfd775f847d",
  "finalsaplingroot": "20bd61d6c449ca57c2424f2dc4e2ae1b3ca16f3817ba97ef9a106d29771ccfd2",
  "time": 1547297224,
  "nonce": "00000000000000000000000000030000000000003c0000800000000000000010",
  "solution": "002890eb47ef08d1824988808544ec5630a45aedb90743ccee7a983873258fbb5c9ffa81df4a8ffeaba8186c754015349501ee27449434cf47628d8a7725e12307d9a767908f75fd5da25a999f9f42d0f3db2c3506bfe79cf3209b7d20e126c94ee26899d3efbd459a1928bc9d02cb28f0785f85f356bff09267a4f6309d0a760b620d02b9284ab3c0c8ceedd86b46645e1f1d3ada45491d124fc6dcd086caca72f4b1ec7d332b44016d9e8358298e936c5aa193b231fff644601894f316af1b484ad777f1582df2779453e743962f7da11a0e87c59c2f34cd0ff818c3e02ea4ec91012053fe802dcfb200552adfcb72d654d97ab79fc1829117340a08e2ce2491d7868352d077013469d0ca7dca9ea2004502b7bcddd78694f45b25c157526335db8b71036e2e67a636bc37f06ff6e567020647d6ea6746b3627e4c35533319b8118fcea495df35551e11b046192a7d012a794f958edfed0e2901169c21334da4d83cc5d81d2651da8995de2f295583dc27b3d41586dd96994a0ec2ea6c9eb0695587bfc3094c186c7b05f839ecc422bd2bb8559dd67deea364352bc776425df455bf1202d275af38920d513ab260bf4163a7d0f526a8365e0ca4afd3d6ac7853c1cd71b5ebe23afab89e78eebb04f1f477e90a3ff9dc5d8646f6bf9165978a6e111e1aa42b438ad851a9fa414292dddff5b24653930ef5013baa687d080f0f5fc65267cb96c72669e4f99bfd25e5ef72b6a9c63bd2acb4397c2b7425c1c458d64a04cb5362d3c2e3bd5f63ab723261945fa82e9f752827600260c6a511f769b667735ae99e0e76fcf7c3b4029b8e5ab6092fcf65a901fb2d97f33d0f81fbbef01887f917fd8c3eba9577330880bc5d0eb11ad5c73b04ca25c746f6dafdea9d408598e9fbc6099e7fe422455ada9eaaa293676cd174568ad3290e3bfddaa962008d21147b58ebe13ee714ef6d5c2d9201b939830411606a470b106acb55b7f5fdc3f9c07dbe789a070b0c619a2a05b27e5ffb9b57f96df93c1704085ddf9e0f2aee7c029482a925d7c3e330f3215660cc331f3206d3bd63a99faa6331fcd1a2e2a484f4e407fd46bb15503d4e5d5cc2e3c5a59245bb79d6f558f3739c172a789b58f18efa23f3cbf4c091757d95873b306eca5a8fcc701ce3bf65af905779b5c49a32b0345a0f650104ebc8292475979505e3170c39a67f26a21d89761763ff6025895782567e22fe70b66a14ed4f7007cf081af98ede5b3a41e0dff354677cb769d3b35aa7300981cdc66383f843137181a40fbd68bd57deac432f048719d860cd9ebeb05e51a3b859f2808b9692811d121486886656ecebbf15e6ab0235d5b23b5938a43c1a2362712cfc256be64ee2b13cdd1156ee2319ee881ffb653d19d4ce7ef706b7552d444d263321790aea01908225da262da19c3d018a5d0d82b160006bef5d2a025743a48b2a8f34a5531e55c75da14ebad15b7f1633ef668352b8aefefaa461daeaf5168667f928b11a374746e7ad7733b76832b1f1c3a122ab635b5dd411f93e3136a13a792baaf28fb6652d5e1ae63883591fffdd8831530e27570414d2faf300559fc53db2622117d921ce0c94dba3b222539934b001f9401eb35832072519239e7921fdf5e6be33d8e3e29872fafa88024f4afd4d9955e56a1462f094dbc9612c281b5d4f32f83c42ac198331bd46452e544901e5c6de327d3e054dca4dafa4e41ff6ca88dd4edcdf4efa019a6c780ece10e3a9d4058f9572b64b69ce56a3a1455ee2b0154065647c855923a6143392e39d15faea6bbdfbd74ae1657d156df92f842fb4de832f99d977956d767d1b1d961fc3559938c09bd32d1b514c71f7cb99560140965d1340e6699dd4810422fd7eafda427bbc7204",
  "bits": "1e198306",
  "difficulty": 80.27639236289298,
  "chainwork": "000000000000000000000000000000000000000000000000000000002425bf9c",
  "previousblockhash": "00000fc705b86e692f1c4de69ed7f5c6ed443a8bb1c9d6829addf4ca7b78c410",
  "nextblockhash": "00000d70b47e71797839cb2691deac2fd845fae8f0c5ec319a73d7a2c9323027"
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblockheader", "params": ["00000124818621bb2edf9e4dbf44faf133d7118053af337c72c2db9a5e5eeeca"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getchaintips

**Usage:** getchaintips

**Description:** 
Return information about all known tips in the block tree, including the main chain as well as orphaned branches.

**Result:**<br/>
```
[
  {
    "height": xxxx,         (numeric) height of the chain tip
    "hash": "xxxx",         (string) block hash of the tip
    "branchlen": 0          (numeric) zero for main chain
    "status": "active"      (string) "active" for the main chain
  },
  {
    "height": xxxx,
    "hash": "xxxx",
    "branchlen": 1          (numeric) length of branch connecting the tip to the main chain
    "status": "xxxx"        (string) status of the chain (active, valid-fork, valid-headers, headers-only, invalid)
  }
]
```

Possible values for status:
1.  "invalid"               This branch contains at least one invalid block
2.  "headers-only"          Not all blocks for this branch are available, but the headers are valid
3.  "valid-headers"         All blocks are available for this branch, but they were never fully validated
4.  "valid-fork"            This branch is not part of the active chain, but is fully validated
5.  "active"                This is the tip of the active main chain, which is certainly valid

**Examples:**<br/>
The output is long, so pruned the data:<br/>
$ `./commercium-cli getchaintips`
```
[
  {
    "height": 1002439,
    "hash": "00000028db2d935feae376ba6a9da70c33510c634f89c6fff4753d664dfaf9d4",
    "branchlen": 0,
    "status": "active"
  },
  {
    "height": 1002370,
    "hash": "000000b804855cc147ab9f4e2aaadf36e1bfa62a7be3defa33fa1a3dc75b6044",
    "branchlen": 1,
    "status": "valid-fork"
  },
  ...
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getchaintips", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getdifficulty

**Usage:** getdifficulty

**Description:** Returns the proof-of-work difficulty as a multiple of the minimum difficulty.

**Result:**<br/>
n.nnn       (numeric) the proof-of-work difficulty as a multiple of the minimum difficulty.

**Examples:**<br/>

$ `./commercium-cli getdifficulty`
```
2056.499992338926
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getdifficulty", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getmempoolinfo

**Usage:** getmempoolinfo

**Description:** Returns details on the active state of the TX memory pool.

**Result:**<br/>
```
{
  "size": xxxxx                (numeric) Current tx count
  "bytes": xxxxx               (numeric) Sum of all tx sizes
  "usage": xxxxx               (numeric) Total memory usage for the mempool
}
```

**Examples:**<br/>
$ `./commercium-cli getmempoolinfo`
```
{
  "size": 2,
  "bytes": 3702,
  "usage": 4784
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getmempoolinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getrawmempool

**Usage:** getrawmempool ( verbose )

**Description:** Returns all transaction ids in memory pool as a json array of string transaction ids.

**Arguments:**<br/>
```
1. verbose           (boolean, optional, default=false) true for a json object, false for array of transaction ids
```

**Result:**<br/>
Result: (for verbose = false):
```
[                     (json array of string)
  "transactionid"     (string) The transaction id
  ,...
]
```

Result: (for verbose = true):
```
{                           (json object)
  "transactionid" : {       (json object)
    "size" : n,             (numeric) transaction size in bytes
    "fee" : n,              (numeric) transaction fee in CMM
    "time" : n,             (numeric) local time transaction entered pool in seconds since 1 Jan 1970 GMT
    "height" : n,           (numeric) block height when transaction entered pool
    "startingpriority" : n, (numeric) priority when transaction entered pool
    "currentpriority" : n,  (numeric) transaction priority now
    "depends" : [           (array) unconfirmed transactions used as inputs for this transaction
        "transactionid",    (string) parent transaction id
       ... ]
  }, ...
}
```

**Examples:**<br/>
$ `./commercium-cli getrawmempool true`
```
{
  "842788b465515e03be660a0cc47ca34f6d59a00acd6c25360a9922ba9b3fcf5a": {
    "size": 1189,
    "fee": 0.00010000,
    "time": 1608085604,
    "height": 998200,
    "startingpriority": 1e+16,
    "currentpriority": 1.000000000042267e+16,
    "depends": [
    ]
  },
  "4fdde200bf5f7a9b566584f2740e41c9252b7898cae627f10eddac47e7dcf89d": {
    "size": 245,
    "fee": 0.00000245,
    "time": 1608085656,
    "height": 998202,
    "startingpriority": 267251395.0515464,
    "currentpriority": 267251395.0515464,
    "depends": [
    ]
  }
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getrawmempool", "params": [true] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getspentinfo

**Usage:** getspentinfo {"txid": "txidhex", "index": n}

**Description:** Returns the txid and index where an output is spent.

WARNING: getspentinfo is disabled.<br/>
To enable it, restart commerciumd with the following command line options:<br/>
-experimentalfeatures and -insightexplorer<br/>

Alternatively add these two lines to the commercium.conf file:<br/>
experimentalfeatures=1<br/>
insightexplorer=1<br/>

**Arguments:**<br/>
```
{
  "txid" (string) The hex string of the txid
  "index" (number) The start block height
}
```

**Result:**<br/>
```
{
  "txid"  (string) The transaction id
  "index"  (number) The spending input index
  ,...
}
```

**Examples:**<br/>
$ `./commercium-cli getspentinfo '{"txid": "244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff", "index": 0}'`
```
error code: -5
error message:
Unable to get spent info
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getspentinfo", "params": [{"txid": "244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff", "index": 0}] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### gettxout

**Usage:** gettxout "txid" n ( includemempool )

**Description:** Returns details about an unspent transaction output.

**Arguments:**<br/>
```
1. "txid"          (string, required) The transaction id
2. n               (numeric, required) vout value
3. includemempool  (boolean, optional) Whether to include the mempool
```

**Result:**<br/>
```
{
  "bestblock" : "hash",    (string) the block hash
  "confirmations" : n,       (numeric) The number of confirmations
  "value" : x.xxx,           (numeric) The transaction value in CMM
  "scriptPubKey" : {         (json object)
     "asm" : "code",       (string)
     "hex" : "hex",        (string)
     "reqSigs" : n,          (numeric) Number of required signatures
     "type" : "pubkeyhash", (string) The type, eg pubkeyhash
     "addresses" : [          (array of string) array of Commercium addresses
        "commerciumaddress"        (string) Commercium address
        ,...
     ]
  },
  "version" : n,              (numeric) The version
  "coinbase" : true|false     (boolean) Coinbase or not
}
```

**Examples:**<br/>
Get unspent transactions<br/>
$ `./commercium-cli listunspent`
```
[
  ...,
  {
    "txid": "244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff",
    "vout": 1,
    "generated": true,
    "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
    "account": "",
    "scriptPubKey": "76a914064feec236a6897e6519a1a04aa3700a033d11ef88ac",
    "amount": 1.80000000,
    "confirmations": 260,
    "spendable": true
  }
]
```

View the details<br/>
$ `./commercium-cli gettxout "244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff" 1`
```
{
  "bestblock": "000000b914221b3aacb90442086df7061fee9548ff96910f27314ca9c156118f",
  "confirmations": 262,
  "value": 1.80000000,
  "scriptPubKey": {
    "asm": "OP_DUP OP_HASH160 064feec236a6897e6519a1a04aa3700a033d11ef OP_EQUALVERIFY OP_CHECKSIG",
    "hex": "76a914064feec236a6897e6519a1a04aa3700a033d11ef88ac",
    "reqSigs": 1,
    "type": "pubkeyhash",
    "addresses": [
      "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F"
    ]
  },
  "version": 4,
  "coinbase": true
}
```

As a json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "gettxout", "params": ["txid", 1] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### gettxoutproof

**Usage:** gettxoutproof ["txid",...] ( blockhash )

**Description:** Returns a hex-encoded proof that "txid" was included in a block.

NOTE: By default this function only works sometimes. This is when there is an
unspent output in the utxo for this transaction. To make it always work,
you need to maintain a transaction index, using the -txindex command line option or
specify the block in which the transaction is included in manually (by blockhash).

Return the raw transaction data.

**Arguments:**<br/>
```
1. "txids"       (string) A json array of txids to filter
    [
      "txid"     (string) A transaction hash
      ,...
    ]
2. "block hash"  (string, optional) If specified, looks for txid in the block with this hash
```

**Result:**<br/>
"data"           (string) A string that is a serialized, hex-encoded data for the proof.

<hr>

### gettxoutsetinfo		

**Usage:** gettxoutsetinfo

**Description:** Returns statistics about the unspent transaction output set.
Note this call may take some time.

**Result:**<br/>
```
{
  "height":n,     (numeric) The current block height (index)
  "bestblock": "hex",   (string) the best block hash hex
  "transactions": n,      (numeric) The number of transactions
  "txouts": n,            (numeric) The number of output transactions
  "bytes_serialized": n,  (numeric) The serialized size
  "hash_serialized": "hash",   (string) The serialized hash
  "total_amount": x.xxx          (numeric) The total amount
}
```

**Examples:**<br/>
$ `./commercium-cli gettxoutsetinfo`
```
{
  "height": 998205,
  "bestblock": "000000e44f553941a5e0fcd961a33a0f069448be915c5f21b5d393fb393a098b",
  "transactions": 660725,
  "txouts": 870587,
  "bytes_serialized": 45250342,
  "hash_serialized": "face963c43e60de3e01da5972be7c6bc892eaad0744d786e8005df66c20c94b8",
  "total_amount": 46925381.08576597
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "gettxoutsetinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### verifychain

**Usage:** verifychain ( checklevel numblocks )

**Description:** Verifies blockchain database.

**Arguments:**<br/>
```
1. checklevel   (numeric, optional, 0-4, default=3) How thorough the block verification is.
2. numblocks    (numeric, optional, default=288, 0=all) The number of blocks to check.
```

**Result:**<br/>
true|false       (boolean) Verified or not

**Examples:**<br/>
$ `./commercium-cli verifychain`
```
true
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "verifychain", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### verifytxoutproof

**Usage:** verifytxoutproof "proof"

**Description:** Verifies that a proof points to a transaction in a block, returning the transaction it commits to and throwing an RPC error if the block is not in our best chain

**Arguments:**<br/>
```
1. "proof"    (string, required) The hex-encoded proof generated by gettxoutproof
```

**Result:**<br/>
```
["txid"]      (array, strings) The txid(s) which the proof commits to, or empty array if the proof is invalid
```

## Commercium

<hr>

### checkbudgets

**Usage:** checkbudgets

**Description:** Initiates a budget check cycle manually

**Examples:**<br/>

$ `./commercium-cli checkbudgets`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "checkbudgets", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### createmasternodekey

**Usage:** createmasternodekey

**Description:** Create a new masternode private key

**Result:**<br/>
"key"    (string) Masternode private key

**Examples:**<br/>
$ `./commercium-cli createmasternodekey`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "createmasternodekey", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getbudgetinfo

**Usage:** getbudgetinfo ( "proposal" )

**Description:** Show current masternode budgets

**Arguments:**<br/>
```
1. "proposal"    (string, optional) Proposal name
```

**Result:**<br/>
```
[
  {
    "Name": "xxxx",               (string) Proposal Name
    "URL": "xxxx",                (string) Proposal URL
    "Hash": "xxxx",               (string) Proposal vote hash
    "FeeHash": "xxxx",            (string) Proposal fee hash
    "BlockStart": n,              (numeric) Proposal starting block
    "BlockEnd": n,                (numeric) Proposal ending block
    "TotalPaymentCount": n,       (numeric) Number of payments
    "RemainingPaymentCount": n,   (numeric) Number of remaining payments
    "PaymentAddress": "xxxx",     (string) Commercium address of payment
    "Ratio": x.xxx,               (numeric) Ratio of yeas vs nays
    "Yeas": n,                    (numeric) Number of yea votes
    "Nays": n,                    (numeric) Number of nay votes
    "Abstains": n,                (numeric) Number of abstains
    "TotalPayment": xxx.xxx,      (numeric) Total payment amount
    "MonthlyPayment": xxx.xxx,    (numeric) Monthly payment amount
    "IsEstablished": true|false,  (boolean) Established (true) or (false)
    "IsValid": true|false,        (boolean) Valid (true) or Invalid (false)
    "IsValidReason": "xxxx",      (string) Error message, if any
    "fValid": true|false,         (boolean) Valid (true) or Invalid (false)
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli getbudgetinfo`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getbudgetinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getbudgetprojection		

**Usage:** getbudgetprojection

**Description:** Show the projection of which proposals will be paid the next cycle

**Result:**<br/>
```
[
  {
    "Name": "xxxx",               (string) Proposal Name
    "URL": "xxxx",                (string) Proposal URL
    "Hash": "xxxx",               (string) Proposal vote hash
    "FeeHash": "xxxx",            (string) Proposal fee hash
    "BlockStart": n,              (numeric) Proposal starting block
    "BlockEnd": n,                (numeric) Proposal ending block
    "TotalPaymentCount": n,       (numeric) Number of payments
    "RemainingPaymentCount": n,   (numeric) Number of remaining payments
    "PaymentAddress": "xxxx",     (string) Commercium address of payment
    "Ratio": x.xxx,               (numeric) Ratio of yeas vs nays
    "Yeas": n,                    (numeric) Number of yea votes
    "Nays": n,                    (numeric) Number of nay votes
    "Abstains": n,                (numeric) Number of abstains
    "TotalPayment": xxx.xxx,      (numeric) Total payment amount
    "MonthlyPayment": xxx.xxx,    (numeric) Monthly payment amount
    "IsEstablished": true|false,  (boolean) Established (true) or (false)
    "IsValid": true|false,        (boolean) Valid (true) or Invalid (false)
    "IsValidReason": "xxxx",      (string) Error message, if any
    "fValid": true|false,         (boolean) Valid (true) or Invalid (false)
    "Alloted": xxx.xxx,           (numeric) Amount alloted in current period
    "TotalBudgetAlloted": xxx.xxx (numeric) Total alloted
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli getbudgetprojection`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getbudgetprojection", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getbudgetvotes		

**Usage:** getbudgetvotes "proposal-name"

**Description:** Print vote information for a budget proposal

**Arguments:**<br/>
```
1. "proposal-name":      (string, required) Name of the proposal
```

**Result:**<br/>
```
[
  {
    "mnId": "xxxx",        (string) Hash of the masternode's collateral transaction
    "nHash": "xxxx",       (string) Hash of the vote
    "Vote": "YES|NO",      (string) Vote cast ('YES' or 'NO')
    "nTime": xxxx,         (numeric) Time in seconds since epoch the vote was cast
    "fValid": true|false,  (boolean) 'true' if the vote is valid, 'false' otherwise
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli getbudgetvotes "test-proposal"`
```
error code: -1
error message:
Unknown proposal name
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getbudgetvotes", "params": ["test-proposal"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getmasternodecount

**Usage:** getmasternodecount

**Description:** Get masternode count values

**Result:**<br/>
```
{
  "total": n,        (numeric) Total masternodes
  "stable": n,       (numeric) Stable count
  "obfcompat": n,    (numeric) Obfuscation Compatible
  "enabled": n,      (numeric) Enabled masternodes
  "inqueue": n       (numeric) Masternodes in queue
}
```

**Examples:**<br/>
$ `./commercium-cli getmasternodecount`
```
{
  "total": 57,
  "stable": 57,
  "obfcompat": 57,
  "enabled": 57,
  "inqueue": 51,
  "ipv4": 56,
  "ipv6": 1,
  "onion": 0
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getmasternodecount", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getmasternodeoutputs		

**Usage:** getmasternodeoutputs

**Description:** Print all masternode transaction outputs

**Result:**<br/>
```
[
  {
    "txhash": "xxxx",    (string) output transaction hash
    "outputidx": n       (numeric) output index number
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli getmasternodeoutputs`
```
[
  {
    "txhash": "be2506c0aee27728d0cdeae507dba2c8fdc17df364ffec3eb9fa3748b2361e03",
    "outputidx": 0
  },
  {
    "txhash": "a3071adfabd2b6e5b80628b2dbd34cd96ad8d0e94519cf3a42503c111643cc08",
    "outputidx": 0
  }, ....
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getmasternodeoutputs", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getmasternodescores		

**Usage:** getmasternodescores ( blocks )

**Description:** Print list of winning masternode by score

**Arguments:**<br/>
```
1. blocks      (numeric, optional) Show the last n blocks (default 10)
```

**Result:**<br/>
```
{
  xxxx: "xxxx"   (numeric : string) Block height : Masternode hash
  ,...
}
```

**Examples:**<br/>
$ `./commercium-cli getmasternodescores`
```
{
  "998156": "d4dde256fb36642be0b03461aec57a41444b064d5870726471bfd9e1acd77815",
  "998157": "d4dde256fb36642be0b03461aec57a41444b064d5870726471bfd9e1acd77815",
  "998158": "d4dde256fb36642be0b03461aec57a41444b064d5870726471bfd9e1acd77815",
  ...
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getmasternodescores", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getmasternodestatus		

**Usage:** getmasternodestatus

**Description:** Print masternode status

**Result:**<br/>
```
{
  "txhash": "xxxx",      (string) Collateral transaction hash
  "outputidx": n,        (numeric) Collateral transaction output index number
  "netaddr": "xxxx",     (string) Masternode network address
  "addr": "xxxx",        (string) Commercium address for masternode payments
  "status": "xxxx",      (string) Masternode status
  "message": "xxxx"      (string) Masternode status message
}
```

**Examples:**<br/>

Not on a masternode:<br/>
$ `./commercium-cli getmasternodestatus`
```
error code: -1
error message:
This is not a masternode
```
On a masternode:<br/>
$ `./commercium-cli getmasternodestatus`
```
[
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getmasternodestatus", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getmasternodewinners		

**Usage:** getmasternodewinners ( blocks "filter" )

**Description:** Print the masternode winners for the last n blocks

**Arguments:**<br/>
```
1. blocks      (numeric, optional) Number of previous blocks to show (default: 10)
2. filter      (string, optional) Search filter matching MN address
```

**Result (single winner):**<br/>
```
[
  {
    "nHeight": n,           (numeric) block height
    "winner": {
      "address": "xxxx",    (string) Commercium Masternode Address
      "nVotes": n,          (numeric) Number of votes for winner
    }
  }
  ,...
]
```
**Result (multiple winners):**<br/>
```
[
  {
    "nHeight": n,           (numeric) block height
    "winner": [
      {
        "address": "xxxx",  (string) Commercium Masternode Address
        "nVotes": n,        (numeric) Number of votes for winner
      }
      ,...
    ]
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli getmasternodewinners`
```
[
  {
    "nHeight": 1002481,
    "winner": {
      "address": "CYMFPvmhcLYNvvvNxEMPVNrmqTTATocvKp",
      "nVotes": 10
    }
  },
  {
    "nHeight": 1002482,
    "winner": {
      "address": "CfBULgHXLjP7zMTYcXDbNdfmToJf6taJVq",
      "nVotes": 10
    }
  },
  ...
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getmasternodewinners", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getnextsuperblock		

**Usage:** getnextsuperblock

**Description:** Print the next super block height

Something is wrong, always prints same negative number.

**Result:**<br/>
n      (numeric) Block height of the next super block

**Examples:**<br/>
$ `./commercium-cli getnextsuperblock`
```
-224058496
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getnextsuperblock", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getpoolinfo

**Usage:** getpoolinfo

**Description:** Returns anonymous pool-related information

**Result:**<br/>
```
{
  "current": "addr",    (string) Commercium address of current masternode
  "state": xxxx,        (string) unknown
  "entries": xxxx,      (numeric) Number of entries
  "accepted": xxxx,     (numeric) Number of entries accepted
}
```

**Examples:**<br/>
$ `./commercium-cli getpoolinfo`
```
{
  "current_masternode": "64.227.109.235:2019",
  "state": 1,
  "entries": 0,
  "entries_accepted": 0
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getpoolinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### listmasternodeconf

**Usage:** listmasternodeconf ( "filter" )

**Description:** Print masternode.conf in JSON format

**Arguments:**<br/>
```
1. "filter"    (string, optional) Filter search text. Partial match on alias, address, txHash, or status.
```

**Result:**<br/>
```
[
  {
    "alias": "xxxx",        (string) masternode alias
    "address": "xxxx",      (string) masternode IP address
    "privateKey": "xxxx",   (string) masternode private key
    "txHash": "xxxx",       (string) transaction hash
    "outputIndex": n,       (numeric) transaction output index
    "status": "xxxx"        (string) masternode status
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli listmasternodeconf`
```
[
  [
  ],
  [
  ],
  ....
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listmasternodeconf", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### listmasternodes

**Usage:** listmasternodes ( "filter" )

**Description:** Get a ranked list of masternodes

Note: "listmasternodes" replaces the deprecated "masternode list"

**Arguments:**<br/>
```
1. "filter"    (string, optional) Filter search text. Partial match by txhash, status, or addr.
```

**Result:**<br/>
```
[
  {
    "rank": n,           (numeric) Masternode Rank (or 0 if not enabled)
    "txhash": "hash",    (string) Collateral transaction hash
    "outidx": n,         (numeric) Collateral transaction output index
    "status": s,         (string) Status (ENABLED/EXPIRED/REMOVE/etc)
    "addr": "addr",      (string) Masternode Commercium address
    "version": v,        (numeric) Masternode protocol version
    "lastseen": ttt,     (numeric) The time in seconds since epoch (Jan 1 1970 GMT) of the last seen
    "activetime": ttt,   (numeric) The time in seconds since epoch (Jan 1 1970 GMT) masternode has been active
    "lastpaid": ttt,     (numeric) The time in seconds since epoch (Jan 1 1970 GMT) masternode was last paid
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli listmasternodes`
```
[
  {
    "rank": 1,
    "network": "ipv4",
    "ip": "167.172.220.101",
    "txhash": "c880cc6217ccd01391e1c40799aa8edba8e588404a91974dc99f0a3fd6e075ff",
    "outidx": 0,
    "status": "ENABLED",
    "addr": "CLLbqBiJ29GE6bq9WHEFBJYjSraRE2t8Rv",
    "version": 170009,
    "lastseen": 1608083812,
    "activetime": 892253,
    "lastpaid": 1608083712
  },
  ...
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listmasternodes", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### masternode

**Usage:** masternode "command"...

**Description:** Set of commands to execute masternode related actions.

This command is depreciated, please see individual command documentation for future reference


**Arguments:**<br/>
```
1. "command"        (string or set of strings, required) The command to execute
```

Available commands:
```
  count        - Print count information of all known masternodes
  current      - Print info on current masternode winner
  debug        - Print masternode status
  genkey       - Generate new masternodeprivkey
  outputs      - Print masternode compatible outputs
  start        - Start masternode configured in commercium.conf
  start-alias  - Start single masternode by assigned alias configured in masternode.conf
  start-<mode> - Start masternodes configured in masternode.conf (<mode>: 'all', 'missing', 'disabled')
  status       - Print masternode status information
  list         - Print list of all known masternodes (see masternodelist for more info)
  list-conf    - Print masternode.conf in JSON format
  winners      - Print list of masternode winners
```		

<hr>

### masternodeconnect		

**Usage:** masternodeconnect "address"

**Description:** Attempts to connect to specified masternode address

**Arguments:**<br/>
```
1. "address"     (string, required) IP or net address to connect to
```

**Examples:**<br/>
$ `./commercium-cli masternodeconnect "192.168.0.6:2019"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "masternodeconnect", "params": ["192.168.0.6:2019"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### masternodecurrent		

**Usage:** Get current masternode winner

**Result:**<br/>
```
{
  "protocol": xxxx,        (numeric) Protocol version
  "txhash": "xxxx",      (string) Collateral transaction hash
  "pubkey": "xxxx",      (string) MN Public key
  "lastseen": xxx,       (numeric) Time since epoch of last seen
  "activeseconds": xxx,  (numeric) Seconds MN has been active
}
```

**Examples:**<br/>
$ `./commercium-cli masternodecurrent`
```
{
  "protocol": 170009,
  "txhash": "1d8638a3902c2f936aa398731c73b312d5cd4f20a2e903a2f16ca19fdd12e611",
  "pubkey": "CWCaBR8zRodgFQGAzMY19rFNVG38ju1tXz",
  "lastseen": 1608345955,
  "activeseconds": 242693
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "masternodecurrent", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### masternodedebug		

**Usage:** masternodedebug

**Description:** Print masternode status

**Result:**<br/>
"status"     (string) Masternode status message

**Examples:**<br/>
$ `./commercium-cli masternodedebug`
```
Masternode successfully started
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "masternodedebug", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### mnbudget		

**Usage:** mnbudget "command"... ( "passphrase" )

**Description:** Vote or show current budgets. This command is depreciated, please see individual command documentation for future reference

Available commands:
```
  prepare            - Prepare proposal for network by signing and creating tx
  submit             - Submit proposal for network
  vote-many          - Vote on many initiatives
  vote-alias         - Vote on an initiative
  vote               - Vote on an initiative/budget
  getvotes           - Show current masternode budgets
  getinfo            - Show current masternode budgets
  show               - Show all budgets
  projection         - Show the projection of which proposals will be paid the next cycle
  check              - Scan proposals and remove invalid
  nextblock          - Get next superblock for budget system
```		

<hr>

### mnbudgetrawvote		

**Usage:** mnbudgetrawvote "masternode-tx-hash" masternode-tx-index "proposal-hash" yes|no time "vote-sig"

**Description:** Compile and relay a proposal vote with provided external signature instead of signing vote internally

**Arguments:**<br/>
```
1. "masternode-tx-hash"  (string, required) Transaction hash for the masternode
2. masternode-tx-index   (numeric, required) Output index for the masternode
3. "proposal-hash"       (string, required) Proposal vote hash
4. yes|no                (boolean, required) Vote to cast
5. time                  (numeric, required) Time since epoch in seconds
6. "vote-sig"            (string, required) External signature
```

**Result:**<br/>
"status"     (string) Vote status or error message

**Examples:**<br/>
$ `./commercium-cli mnbudgetrawvote`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "mnbudgetrawvote", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### mnbudgetvote		

**Usage:** mnbudgetvote "local|many|alias" "votehash" "yes|no" ( "alias" )

**Description:** Vote on a budget proposal

**Arguments:**<br/>
```
1. "mode"      (string, required) The voting mode. 'local' for voting directly from a masternode, 'many' for voting with a MN controller and casting the same vote for each MN, 'alias' for voting with a MN controller and casting a vote for a single MN
2. "votehash"  (string, required) The vote hash for the proposal
3. "votecast"  (string, required) Your vote. 'yes' to vote for the proposal, 'no' to vote against
4. "alias"     (string, required for 'alias' mode) The MN alias to cast a vote for.
```

**Result:**<br/>
```
{
  "overall": "xxxx",      (string) The overall status message for the vote cast
  "detail": [
    {
      "node": "xxxx",      (string) 'local' or the MN alias
      "result": "xxxx",    (string) Either 'Success' or 'Failed'
      "error": "xxxx",     (string) Error message, if vote failed
    }
    ,...
  ]
}
```

**Examples:**<br/>
$ `./commercium-cli mnbudgetvote "local" "ed2f83cedee59a91406f5f47ec4d60bf5a7f9ee6293913c82976bd2d3a658041" "yes"`
```
{
  "overall": "Voted successfully 0 time(s) and failed 1 time(s).",
  "detail": [
    {
      "node": "local",
      "result": "failed",
      "error": "Masternode signing error, could not set key correctly: Invalid private key."
    }
  ]
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "mnbudgetvote", "params": ["local" "ed2f83cedee59a91406f5f47ec4d60bf5a7f9ee6293913c82976bd2d3a658041" "yes"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### mnfinalbudget		

**Usage:** mnfinalbudget "command"... ( "passphrase" )

**Description:** Vote or show current budgets

Available commands:
```
  vote-many   - Vote on a finalized budget
  vote        - Vote on a finalized budget
  show        - Show existing finalized budgets
  getvotes     - Get vote information for each finalized budget
```
<hr>

### mnsync		

**Usage:** mnsync "status|reset"

**Description:** Returns the sync status or resets sync.

**Arguments:**<br/>
```
1. "mode"    (string, required) either 'status' or 'reset'
```

**Result:**<br/>
Result ('status' mode):<br/>
```
{
  "IsBlockchainSynced": true|false,    (boolean) 'true' if blockchain is synced
  "lastMasternodeList": xxxx,        (numeric) Timestamp of last MN list message
  "lastMasternodeWinner": xxxx,      (numeric) Timestamp of last MN winner message
  "lastBudgetItem": xxxx,            (numeric) Timestamp of last MN budget message
  "lastFailure": xxxx,           (numeric) Timestamp of last failed sync
  "nCountFailures": n,           (numeric) Number of failed syncs (total)
  "sumMasternodeList": n,        (numeric) Number of MN list messages (total)
  "sumMasternodeWinner": n,      (numeric) Number of MN winner messages (total)
  "sumBudgetItemProp": n,        (numeric) Number of MN budget messages (total)
  "sumBudgetItemFin": n,         (numeric) Number of MN budget finalization messages (total)
  "countMasternodeList": n,      (numeric) Number of MN list messages (local)
  "countMasternodeWinner": n,    (numeric) Number of MN winner messages (local)
  "countBudgetItemProp": n,      (numeric) Number of MN budget messages (local)
  "countBudgetItemFin": n,       (numeric) Number of MN budget finalization messages (local)
  "RequestedMasternodeAssets": n, (numeric) Status code of last sync phase
  "RequestedMasternodeAttempt": n, (numeric) Status code of last sync attempt
}
```

Result ('reset' mode):<br/>
```
"status"     (string) 'success'
```

**Examples:**<br/>
$ `./commercium-cli mnsync "status"`
```
{
  "IsBlockchainSynced": true,
  "lastMasternodeList": 1608284061,
  "lastMasternodeWinner": 1608346808,
  "lastBudgetItem": 0,
  "lastFailure": 0,
  "nCountFailures": 0,
  "sumMasternodeList": 260,
  "sumMasternodeWinner": 3020,
  "sumBudgetItemProp": 0,
  "sumBudgetItemFin": 0,
  "countMasternodeList": 4,
  "countMasternodeWinner": 4,
  "countBudgetItemProp": 5,
  "countBudgetItemFin": 5,
  "RequestedMasternodeAssets": 999,
  "RequestedMasternodeAttempt": 0
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "mnsync", "params": ["status"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### obfuscation
O	Obfuscation is not supported any more. User Zerocoin

<hr>

### preparebudget		

**Usage:** preparebudget "proposal-name" "url" payment-count block-start "commercium-address" monthy-payment

**Description:** Prepare proposal for network by signing and creating tx

**Arguments:**<br/>
```
1. "proposal-name":  (string, required) Desired proposal name (20 character limit)
2. "url":            (string, required) URL of proposal details (64 character limit)
3. payment-count:    (numeric, required) Total number of monthly payments
4. block-start:      (numeric, required) Starting super block height
5. "commercium-address":   (string, required) Commercium address to send payments to
6. monthly-payment:  (numeric, required) Monthly payment amount
```

**Result:**<br/>
"xxxx"       (string) proposal fee hash (if successful) or error message (if failed)

**Examples:**<br/>

$ `./commercium-cli preparebudget "test-proposal" "https://commercium.net/t/test-proposal" 2 820800 "C9oc6C3dttUbv8zd7zGNq1qKBGf4ZQ1XEE" 500`
```
error code: -1
error message:
JSON value is not an integer as expected
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "preparebudget", "params": ["test-proposal" "https://commercium.net/t/test-proposal" 2 820800 "C9oc6C3dttUbv8zd7zGNq1qKBGf4ZQ1XEE" 500] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### spork		

**Usage:** spork <name> [<value>]

**Arguments:**<br/>
```
<name> is the corresponding spork name, or 'show' to show all current spork settings, active to show which sporks are active <value> is a epoch datetime to enable or disable spork
```

**Examples:**<br/>
$ `./commercium-cli spork show`
```
{
  "SPORK_2_SWIFTTX": 978307200,
  "SPORK_3_SWIFTTX_BLOCK_FILTERING": 1424217600,
  "SPORK_5_MAX_VALUE": 1000,
  "SPORK_7_MASTERNODE_SCANNING": 978307200,
  "SPORK_8_MASTERNODE_PAYMENT_ENFORCEMENT": 1546862400,
  "SPORK_9_MASTERNODE_BUDGET_ENFORCEMENT": 4070908800,
  "SPORK_10_MASTERNODE_PAY_UPDATED_NODES": 4070908800,
  "SPORK_11_LOCK_INVALID_UTXO": 4070908800,
  "SPORK_13_ENABLE_SUPERBLOCKS": 4070908800
}
```

<hr>

### startalias		

**Usage:** startalias "aliasname"

**Description:** Attempts to start an alias

**Arguments:**<br/>
```
1. "aliasname"     (string, required) alias name
```

**Examples:**<br/>
$ `./commercium-cli startalias "mn1"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "startalias", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### startmasternode		

**Usage:** startmasternode "local|all|many|missing|disabled|alias" lockwallet ( "alias" )

**Description:** Attempts to start one or more masternode(s)

**Arguments:**<br/>
```
1. set         (string, required) Specify which set of masternode(s) to start.
2. lockwallet  (boolean, required) Lock wallet after completion.
3. alias       (string) Masternode alias. Required if using 'alias' as the set.
```

**Result:**<br/>
Result: (for 'local' set):<br/>
"status"     (string) Masternode status message

Result: (for other sets):<br/>
```
{
  "overall": "xxxx",     (string) Overall status message
  "detail": [
    {
      "node": "xxxx",    (string) Node name or alias
      "result": "xxxx",  (string) 'success' or 'failed'
      "error": "xxxx"    (string) Error message, if failed
    }
    ,...
  ]
}
```

**Examples:**<br/>
$ `./commercium-cli startmasternode "alias" "0" "my_mn"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "startmasternode", "params": ["alias" "0" "my_mn"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### submitbudget

**Usage:** submitbudget "proposal-name" "url" payment-count block-start "commercium-address" monthy-payment "fee-tx"

**Description:** Submit proposal to the network

**Arguments:**<br/>
```
1. "proposal-name":  (string, required) Desired proposal name (20 character limit)
2. "url":            (string, required) URL of proposal details (64 character limit)
3. payment-count:    (numeric, required) Total number of monthly payments
4. block-start:      (numeric, required) Starting super block height
5. "commercium-address":   (string, required) Commercium address to send payments to
6. monthly-payment:  (numeric, required) Monthly payment amount
7. "fee-tx":         (string, required) Transaction hash from preparebudget command
```

**Result:**<br/>
"xxxx"       (string) proposal hash (if successful) or error message (if failed)

**Examples:**<br/>
$ `./commercium-cli submitbudget "test-proposal" "https://commercium.net/t/test-proposal" 2 820800 "C9oc6C3dttUbv8zd7zGNq1qKBGf4ZQ1XEE" 500`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "submitbudget", "params": ["test-proposal" "https://commercium.net/t/test-proposal" 2 820800 "C9oc6C3dttUbv8zd7zGNq1qKBGf4ZQ1XEE" 500] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

## Control

<hr>

### getalldata

**Usage:** getalldata "datatype transactiontype "

**Description:** Returns all data about the account.

**Arguments:**<br/>
```
1. "datatype"     (integer, required)<br/>
                    Value of 0: Return address, balance, transactions and blockchain info<br/>
                    Value of 1: Return address, balance, blockchain info<br/>
                    Value of 2: Return transactions and blockchain info<br/>
2. "transactiontype"     (integer, optional)<br/>
                    Value of 1: Return all transactions in the last 24 hours<br/>
                    Value of 2: Return all transactions in the last 7 days<br/>
                    Value of 3: Return all transactions in the last 30 days<br/>
                    Other number: Return all transactions in the last 24 hours<br/>
```

**Results:**<br/>
TODO

**Examples:**<br/>
NOTE: This is heavily truncated ... it is a long file and takes a while to run.

```
$ ./commercium-cli getalldata 0
{
  "connectionCount": 30,
  "besttime": 1608087506,
  "bestblockhash": "000000e5a610d817969bc01f05c53091659c5a77f7b321bf09b9952d49a3ba38",
  "transparentbalance": "7282.70642376",
  "privatebalance": "0.00",
  "lockedbalance": "100000.00",
  "totalbalance": "107282.70642376",
  "remainingValue": 950.40000000,
  "unconfirmedbalance": "0.00",
  "immaturebalance": "88.20",
  "addressbalance": [
    {
      "CGWDz63Ua1PdPypfFE7ofmMvDXHKLwbNRA": {
        "amount": 0.00000000,
        "ismine": true
      },
      "CGXeK94Bu8Ju9sjyfU3VncGBgh1hwyCKeS": {
        "amount": 0.00000000,
        "ismine": true
      },
      "zs15l49dzdj50e4r8h93ykxzxjxygylsp8788pxf56u440yfc3d38e7qt4gfuau6xdv87myye5ek7s": {
         "amount": 0.00000000,
         "ismine": true
       },
       "zs1a56gfj8n7uax7pqvu4n3yf2h96y2dm0tty3sx6dncu50fnjzydm5adnkyylfke0hs85ejg4w6sw": {
         "amount": 0.00000000,
         "ismine": true
       }
     }
   ],
   "listtransactions": [
     {
       "account": "",
       "address": "CagACW6teJ1igEHyN4T3aAKdPxE7iR3iii",
       "category": "generate",
       "amount": 1.80000000,
       "vout": 1,
       "confirmations": 1409,
       "generated": true,
       "blockhash": "0000008868962930496053017be45fe431e9841c92260f36e8352973a4f49772",
       "blockindex": 0,
       "blocktime": 1608001452,
       "expiryheight": 0,
       "txid": "3c502339e65a03d45110fd2d4de9a1514bba1e89c260257be1f42394744c428f",
       "walletconflicts": [
       ],
       "time": 1608001452,
       "timereceived": 1608001457,
       "vjoinsplit": [
       ],
       "size": 252
     },
     {
       "account": "",
       "address": "CYvXPm7WPMuv6p2vrLiXAtAiJ9GPcbxt2j",
       "category": "immature",
       "amount": 1.80000000,
       "vout": 0,
       "confirmations": 1,
       "generated": true,
       "blockhash": "000000e5a610d817969bc01f05c53091659c5a77f7b321bf09b9952d49a3ba38",
       "blockindex": 0,
       "blocktime": 1608087506,
       "expiryheight": 0,
       "txid": "968f512e24e990134c52cf02cfe1dc95e26dfcf544412d9e398d9cbebd78219b",
       "walletconflicts": [
       ],
       "time": 1608087506,
       "timereceived": 1608087520,
       "vjoinsplit": [
       ],
       "size": 197
     }
   ]
 }

> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getalldata", "params": [0] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/
```

<hr>

### getinfo

**Usage:** getinfo

**Description:** Returns an object containing various state information.                                                                                                              

**Result:**<br/>
```
{                                                                                                                                                             
  "version": xxxxx,           (numeric) the server version                                                                                                    
  "protocolversion": xxxxx,   (numeric) the protocol version                                                                                                  
  "walletversion": xxxxx,     (numeric) the wallet version                                                                                                    
  "balance": xxxxxxx,         (numeric) the total Commercium balance of the wallet                                                                            
  "blocks": xxxxxx,           (numeric) the current number of blocks processed in the server                                                                  
  "timeoffset": xxxxx,        (numeric) the time offset                                                                                                       
  "connections": xxxxx,       (numeric) the number of connections                                                                                             
  "proxy": "host:port",       (string, optional) the proxy used by the server                                                                                   
  "difficulty": xxxxxx,       (numeric) the current difficulty                                                                                                
  "testnet": true|false,      (boolean) if the server is using testnet or not                                                                                 
  "keypoololdest": xxxxxx,    (numeric) the timestamp (seconds since GMT epoch) of the oldest pre-generated key in the key pool                               
  "keypoolsize": xxxx,        (numeric) how many new keys are pre-generated                                                                                   
  "unlocked_until": ttt,      (numeric) the timestamp in seconds since epoch (midnight Jan 1 1970 GMT) that the wallet is unlocked for transfers, or 0 if the wallet is locked                                                                                                                                              
  "paytxfee": x.xxxx,         (numeric) the transaction fee set in CMM/kB                                                                                     
  "relayfee": x.xxxx,         (numeric) minimum relay fee for non-free transactions in CMM/kB                                                                 
  "errors": "..."             (string) any error messages                                                                                                       
}                                                                                                                                                             
```

**Examples:**<br/>
```                                                                                                                                                 
$ ./commercium-cli getinfo
{
  "version": 2000350,
  "protocolversion": 170009,
  "walletversion": 60000,
  "balance": 2707333.10642376,
  "blocks": 998276,
  "timeoffset": 0,
  "connections": 30,
  "proxy": "",
  "difficulty": 1797.740017948272,
  "testnet": false,
  "keypoololdest": 1546495732,
  "keypoolsize": 101,
  "paytxfee": 0.00000000,
  "relayfee": 0.00000100,
  "errors": ""
}

> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/    
```

<hr>

### help

**Usage:** help ( "command" )

**Description:** List all commands, or get help for a specified command.

**Arguments:**<br/>
```
1. "command"     (string, optional) The command to get help on
```

**Result:**<br/>
"text"     (string) The help text

**Examples:**<br/>

$ `./commercium-cli help help`
```
help ( "command" )

List all commands, or get help for a specified command.

Arguments:
```
1. "command"     (string, optional) The command to get help on
```

Result:
"text"     (string) The help text
```

<hr>

### stop

**Usage:** stop

**Description:** Stop Commercium server.

Stops the commerciumd daemon.

<hr>

## Disclosure

<hr>

### z_getpaymentdisclosure

**Usage:** z_getpaymentdisclosure "txid" "js_index" "output_index" ("message")

**Description:** Generate a payment disclosure for a given joinsplit output.

EXPERIMENTAL FEATURE

WARNING: z_getpaymentdisclosure is disabled.
To enable it, restart zcashd with the -experimentalfeatures and
-paymentdisclosure commandline options, or add these two lines
to the commercium.conf file:

experimentalfeatures=1<br/>
paymentdisclosure=1<br/>

**Arguments:**<br/>
```
1. "txid"            (string, required)
2. "js_index"        (string, required)
3. "output_index"    (string, required)
4. "message"         (string, optional)
```

**Result:**<br/>
"paymentdisclosure"  (string) Hex data string, with "zpd:" prefix.

**Examples:**<br/>
$ `./commercium-cli z_getpaymentdisclosure 96f12882450429324d5f3b48630e3168220e49ab7b0f066e5c2935a6b88bb0f2 0 0 "refund"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_getpaymentdisclosure", "params": ["96f12882450429324d5f3b48630e3168220e49ab7b0f066e5c2935a6b88bb0f2", 0, 0, "refund"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_validatepaymentdisclosure

**Usage:** z_validatepaymentdisclosure "paymentdisclosure"

**Description:** Validates a payment disclosure.

EXPERIMENTAL FEATURE

WARNING: z_validatepaymentdisclosure is disabled.
To enable it, restart zcashd with the -experimentalfeatures and
-paymentdisclosure commandline options, or add these two lines
to the commercium.conf file:

experimentalfeatures=1<br/>
paymentdisclosure=1

**Arguments:**<br/>
```
1. "paymentdisclosure"     (string, required) Hex data string, with "zpd:" prefix.
```

**Examples:**<br/>
$ `./commercium-cli z_validatepaymentdisclosure "zpd:706462ff004c561a0447ba2ec51184e6c204..."`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_validatepaymentdisclosure", "params": ["zpd:706462ff004c561a0447ba2ec51184e6c204..."] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

## Generating

<hr>

### generate

**Usage:** generate numblocks

**Description:** Mine blocks immediately (before the RPC call returns)

Note: this function can only be used on the regtest network

**Arguments:**<br/>
```
1. numblocks    (numeric) How many blocks are generated immediately.
```

**Result:**<br/>
[ blockhashes ]     (array) hashes of blocks generated

**Examples:**<br/>
Generate 11 blocks<br/>
$ `./commercium-cli generate 11`

<hr>

### getgenerate

**Usage:** getgenerate

**Description:** Return if the server is set to generate coins or not. The default is false.
It is set with the command line argument -gen (or commercium.conf setting gen). 
It can also be set with the setgenerate call.

**Arguments:**<br/>
```
true|false      (boolean) If the server is set to generate coins or not
```

**Examples:**<br/>
$ `./commercium-cli getgenerate`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getgenerate", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### setgenerate

**Usage:** setgenerate generate ( genproclimit )

**Description:** Set 'generate' true or false to turn generation on or off.
Generation is limited to 'genproclimit' processors, -1 is unlimited.
See the getgenerate call for the current setting.

**Arguments:**<br/>
```
1. generate         (boolean, required) Set to true to turn on generation, off to turn off.
2. genproclimit     (numeric, optional) Set the processor limit for when generation is on. Can be -1 for unlimited.
```

**Examples:**<br/>
Set the generation on with a limit of one processor<br/>
$ `./commercium-cli setgenerate true 1`

Check the setting<br/>
$ `./commercium-cli getgenerate`

Turn off generation<br/>
$ `./commercium-cli setgenerate false`

Using json rpc<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "setgenerate", "params": [true, 1] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

## Mining

<hr>

### getblocksubsidy

**Usage:** getblocksubsidy height

**Description:** Returns block subsidy reward, taking into account the mining slow start and the founders reward, of block at index provided.

**Arguments:**<br/>
```
1. height         (numeric, optional) The block height.  If not provided, defaults to the current height of the chain.
```

**Result:**<br/>
```
{
  "miner" : x.xxx           (numeric) The mining reward amount in CMM.
  "founders" : x.xxx        (numeric) The founders reward amount in CMM.
}
```

**Examples:**<br/>
$ `./commercium-cli getblocksubsidy 1000`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblockubsidy", "params": [1000] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getblocktemplate

**Usage:** getblocktemplate ( "jsonrequestobject" )

**Description:** If the request parameters include a 'mode' key, that is used to explicitly select between the default 'template' request or a 'proposal'.
It returns data needed to construct a block to work on.
See https://en.bitcoin.it/wiki/BIP_0022 for full specification.

**Arguments:**<br/>
```
1. "jsonrequestobject"       (string, optional) A json object in the following spec
     {
       "mode":"template"    (string, optional) This must be set to "template" or omitted
       "capabilities":[       (array, optional) A list of strings
           "support"           (string) client side supported feature, 'longpoll', 'coinbasetxn', 'coinbasevalue', 'proposal', 'serverlist', 'workid'
           ,...
         ]
     }
```

**Result:**<br/>
```
{
  "version" : n,                     (numeric) The block version
  "previousblockhash" : "xxxx",    (string) The hash of current highest block
  "finalsaplingroothash" : "xxxx", (string) The hash of the final sapling root
  "transactions" : [                 (array) contents of non-coinbase transactions that should be included in the next block
      {
         "data" : "xxxx",          (string) transaction data encoded in hexadecimal (byte-for-byte)
         "hash" : "xxxx",          (string) hash/id encoded in little-endian hexadecimal
         "depends" : [              (array) array of numbers
             n                        (numeric) transactions before this one (by 1-based index in 'transactions' list) that must be present in the final block if this one is
             ,...
         ],
         "fee": n,                   (numeric) difference in value between transaction inputs and outputs (in Satoshis); for coinbase transactions, this is a negative Number of the total collected block fees (ie, not including the block subsidy); if key is not present, fee is unknown and clients MUST NOT assume there isn't one
         "sigops" : n,               (numeric) total number of SigOps, as counted for purposes of block limits; if key is not present, sigop count is unknown and clients MUST NOT assume there aren't any
         "required" : true|false     (boolean) if provided and true, this transaction must be in the final block
      }
      ,...
  ],
  "coinbasetxn" : { ... },           (json object) information for coinbase transaction
  "target" : "xxxx",               (string) The hash target
  "mintime" : xxx,                   (numeric) The minimum timestamp appropriate for next block time in seconds since epoch (Jan 1 1970 GMT)
  "mutable" : [                      (array of string) list of ways the block template may be changed
     "value"                         (string) A way the block template may be changed, e.g. 'time', 'transactions', 'prevblock'
     ,...
  ],
  "noncerange" : "00000000ffffffff",   (string) A range of valid nonces
  "sigoplimit" : n,                 (numeric) limit of sigops in blocks
  "sizelimit" : n,                  (numeric) limit of block size
  "curtime" : ttt,                  (numeric) current timestamp in seconds since epoch (Jan 1 1970 GMT)
  "bits" : "xxx",                 (string) compressed target of next block
  "height" : n                      (numeric) The height of the next block
  "payee" : "xxx",                (string) required payee for the next block
  "payee_amount" : n,               (numeric) required amount to pay
  "votes" : [
                     (array) show vote candidates
        { ... }                       (json object) vote candidate
        ,...
  ],
  "masternode_payments" : true|false,         (boolean) true, if masternode payments are enabled
  "enforce_masternode_payments" : true|false  (boolean) true, if masternode payments are enforced
}
```

**Examples:**<br/>
$ `./commercium-cli getblocktemplate`
```
{
  "capabilities": [
    "proposal"
  ],
  "version": 4,
  "previousblockhash": "000000459056345553a33f98e943e9d4685bcbae4764a02172a2e12e01675ab3",
  "finalsaplingroothash": "0934d5d958d316802eab4a4a5447e1158edb136babf83cb58078b883f2197a25",
  "transactions": [
  ],
  "coinbasetxn": {
    "data": "0400008085202f89010000000000000000000000000000000000000000000000000000000000000000ffffffff0503594c0f00ffffffff0200ef1c0d000000001976a914f22a9228f7bce43d7620de8c6cd76d9d1ac2cffd88ac0095ba0a000000001976a914c6fe3335b3d2887d2e90f4354dfbc6376726769788ac000000006d4c0f000000000000000000000000",
    "hash": "e835a360d78ed57a980bea116c57ce718bf90859e4253f6dbc15df9f5660064e",
    "depends": [
    ],
    "fee": 0,
    "sigops": 2,
    "foundersreward": 180000000,
    "required": true
  },
  "longpollid": "000000459056345553a33f98e943e9d4685bcbae4764a02172a2e12e01675ab31763",
  "target": "000001347b000000000000000000000000000000000000000000000000000000",
  "mintime": 1608350948,
  "mutable": [
    "time",
    "transactions",
    "prevblock"
  ],
  "noncerange": "00000000ffffffff",
  "sigoplimit": 20000,
  "sizelimit": 2000000,
  "curtime": 1608351131,
  "bits": "1e01347b",
  "height": 1002585,
  "votes": [
  ],
  "payee": "Cac4t9mWWsyt4Vuu8MhAJ9FwSFbZvcfPH1",
  "payee_amount": 180000000,
  "masternode_payments": "true",
  "enforce_masternode_payments": true
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblocktemplate", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getlocalsolps

**Usage:** getlocalsolps

**Description:** Returns the average local solutions per second since this node was started.
This is the same information shown on the metrics screen (if enabled).

**Result:**<br/>
xxx.xxxxx     (numeric) Solutions per second average

**Examples:**<br/>
$ `./commercium-cli getlocalsolps`
```
0
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getlocalsolps", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getmininginfo

**Usage:** getmininginfo

**Description:** Returns a json object containing mining-related information.

**Result:**<br/>
```
{
  "blocks": nnn,             (numeric) The current block
  "currentblocksize": nnn,   (numeric) The last block size
  "currentblocktx": nnn,     (numeric) The last block transaction
  "difficulty": xxx.xxxxx    (numeric) The current difficulty
  "errors": "..."            (string) Current errors
  "generate": true|false     (boolean) If the generation is on or off (see getgenerate or setgenerate calls)
  "genproclimit": n          (numeric) The processor limit for generation. -1 if no generation. (see getgenerate or setgenerate calls)
  "localsolps": xxx.xxxxx    (numeric) The average local solution rate in Sol/s since this node was started
  "networksolps": x          (numeric) The estimated network solution rate in Sol/s
  "pooledtx": n              (numeric) The size of the mem pool
  "testnet": true|false      (boolean) If using testnet or not
  "chain": "xxxx",           (string) current network name as defined in BIP70 (main, test, regtest)
}
```

**Examples:**<br/>
$ `./commercium-cli getmininginfo`
```
{
  "blocks": 998281,
  "currentblocksize": 0,
  "currentblocktx": 0,
  "difficulty": 2015.761624414274,
  "errors": "",
  "genproclimit": -1,
  "localsolps": 0,
  "networksolps": 248024,
  "networkhashps": 248024,
  "pooledtx": 1,
  "testnet": false,
  "chain": "main",
  "generate": false
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getmininginfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`


<hr>

### getnetworkhashps

**Usage:** getnetworkhashps ( blocks height )

**Description:** DEPRECATED - left for backwards-compatibility. Use getnetworksolps instead.

Returns the estimated network solutions per second based on the last n blocks.
Pass in [blocks] to override # of blocks, -1 specifies over difficulty averaging window.
Pass in [height] to estimate the network speed at the time when a certain block was found.

**Arguments:**<br/>
```
1. blocks     (numeric, optional, default=120) The number of blocks, or -1 for blocks over difficulty averaging window.
2. height     (numeric, optional, default=-1) To estimate at the time of the given height.
```

**Result:**<br/>
x             (numeric) Solutions per second estimated

**Examples:**<br/>
$ `./commercium-cli getnetworkhashps`
```
246925
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getnetworkhashps", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getnetworksolps

**Usage:** getnetworksolps ( blocks height )

**Description:** Returns the estimated network solutions per second based on the last n blocks.
Pass in [blocks] to override # of blocks, -1 specifies over difficulty averaging window.
Pass in [height] to estimate the network speed at the time when a certain block was found.

**Arguments:**<br/>
```
1. blocks     (numeric, optional, default=120) The number of blocks, or -1 for blocks over difficulty averaging window.
2. height     (numeric, optional, default=-1) To estimate at the time of the given height.
```

**Result:**<br/>
x             (numeric) Solutions per second estimated

**Examples:**<br/>
$ `./commercium-cli getnetworksolps`
```
245697
```
$ `./commercium-cli getnetworksolps -1`
```
393941
```
$ `./commercium-cli getnetworksolps 998282`
```
406158
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getnetworksolps", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### prioritisetransaction

**Usage:** prioritisetransaction <txid> <priority delta> <fee delta>

**Description:** Accepts the transaction into mined blocks at a higher (or lower) priority

**Arguments:**<br/>
```
1. "txid"       (string, required) The transaction id.
2. priority delta (numeric, required) The priority to add or subtract.
                  The transaction selection algorithm considers the tx as it would have a higher priority.
                  (priority of a transaction is calculated: coinage * value_in_satoshis / txsize)
3. fee delta      (numeric, required) The fee value (in satoshis) to add (or subtract, if negative).
                  The fee is not actually paid, only the algorithm for selecting transactions into a block
                  considers the transaction as it would have paid a higher (or lower) fee.
```

**Result:**<br/>
true              (boolean) Returns true

**Examples:**<br/>
$ `./commercium-cli prioritisetransaction "txid" 0.0 10000`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "prioritisetransaction", "params": ["txid", 0.0, 10000] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### submitblock

**Usage:** submitblock "hexdata" ( "jsonparametersobject" )

**Description:** Attempts to submit new block to network.

The 'jsonparametersobject' parameter is currently ignored.
See https://en.bitcoin.it/wiki/BIP_0022 for full specification.

**Arguments:**<br/>
```
1. "hexdata"    (string, required) the hex-encoded block data to submit
2. "jsonparametersobject"     (string, optional) object of optional parameters
    {
      "workid" : "id"    (string, optional) if the server provided a workid, it MUST be included with submissions
    }
```

**Result:**<br/>
"duplicate" - node already has valid copy of block<br/>
"duplicate-invalid" - node already has block, but it is invalid<br/>
"duplicate-inconclusive" - node already has block but has not validated it<br/>
"inconclusive" - node has not validated the block, it may not be on the node's current best chain<br/>
"rejected" - block was rejected as invalid<br/>
For more information on submitblock parameters and results, see: https://github.com/bitcoin/bips/blob/master/bip-0022.mediawiki#block-submission

**Examples:**<br/>
$ `./commercium-cli submitblock "mydata"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "submitblock", "params": ["mydata"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

## Network

<hr>

### addnode

**Usage:** addnode "node" "add|remove|onetry"

**Description:** Attempts add or remove a node from the addnode list.
Or try a connection to a node once.

**Arguments:**<br/>
```
1. "node"     (string, required) The node (see [getpeerinfo](#getpeerinfo) for nodes)
2. "command"  (string, required) 'add' to add a node to the list, 'remove' to remove a node from the list, 'onetry' to try a connection to the node once
```

**Examples:**<br/>
$ `./commercium-cli addnode "192.168.0.6:2018" "onetry"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "addnode", "params": ["192.168.0.6:2018", "onetry"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### clearbanned

**Usage:** clearbanned

**Description:** Clear all banned IPs.

**Examples:**<br/>
$ `./commercium-cli clearbanned`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "clearbanned", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### disconnectnode

**Usage:** disconnectnode "node"

**Description:** Immediately disconnects from the specified node.

**Arguments:**<br/>
```
1. "node"     (string, required) The node (see [getpeerinfo](#getpeerinfo) for nodes)
```

**Examples:**<br/>
$ `./commercium-cli disconnectnode "192.168.0.6:2019"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "disconnectnode", "params": ["192.168.0.6:2019"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getaddednodeinfo

**Usage:** getaddednodeinfo dns ( "node" )

**Description:** Returns information about the given added node, or all added nodes (note that onetry addnodes are not listed here). If dns is false, only a list of added nodes will be provided, otherwise connected information will also be available.

Nodes are added or removed via [addnode](#addnode) or by setting "addnode=seed01.commercium.net" (for example) in commercium.conf

**Arguments:**<br/>
```
1. dns        (boolean, required) If false, only a list of added nodes will be provided, otherwise connected information will also be available.
2. "node"     (string, optional) If provided, return information about this specific node, otherwise all nodes are returned.
```

**Result:**<br/>
```
[
  {
    "addednode" : "116.203.215.251",          (string) The node ip address
    "connected" : true|false,                 (boolean) If connected
    "addresses" : [
       {
         "address" : "116.203.215.251:2019",  (string) The Commercium server host and port
         "connected" : "outbound"             (string) connection, inbound or outbound
       }
       ,...
     ]
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli getaddednodeinfo true`
```
[
  {
    "addednode": "seed01.commercium.net",
    "connected": true,
    "addresses": [
      {
        "address": "116.203.215.251:2019",
        "connected": "outbound"
      }
    ]
  }
]
```
$ `./commercium-cli getaddednodeinfo false`
```
[
  {
    "addednode": "seed01.commercium.net",
  }
]
```

$ `./commercium-cli getaddednodeinfo true "149.248.63.143"`
```
error code: -24
error message:
Error: Node has not been added.
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddednodeinfo", "params": [true, "seed01.commercium.net"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    {
      "addednode": "seed01.commercium.net",
      "connected": false,
      "addresses": [
        {
          "address": "116.203.215.251:2019",
          "connected": "false"
        }
      ]
    }
  ],
  "error": null,
  "id": "curltest"
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddednodeinfo", "params": [false, "seed01.commercium.net"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    {
      "addednode": "seed01.commercium.net"
    }
  ],
  "error": null,
  "id": "curltest"
}
```

<hr>

### getconnectioncount

**Usage:** getconnectioncount

**Description:** Returns the number of connections to other nodes.

**Result:**<br/>
Result:
n          (numeric) The connection count

**Examples:**<br/>
$ `./commercium-cli getconnectioncount`
```
30
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getconnectioncount", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getdeprecationinfo

**Usage:** getdeprecationinfo

**Description:** Returns an object containing current version and deprecation block height. Applicable only on mainnet.

**Result:**<br/>
```
{
  "version": xxxxx,                      (numeric) the server version
  "subversion": "/MagicBean:x.y.z[-v]/",     (string) the server subversion string
  "deprecationheight": xxxxx,            (numeric) the block height at which this version will deprecate and shut down
}
```
**Examples:**<br/>
$ `./commercium-cli getdeprecationinfo`
```
{
  "version": 3000450,
  "subversion": "/MagicBean:3.0.4/",
  "deprecationheight": 1524160
}
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getdeprecationinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": {
    "version": 3000450,
    "subversion": "/MagicBean:3.0.4/",
    "deprecationheight": 1524160
  },
  "error": null,
  "id": "curltest"
}
```

<hr>

### getnettotals

**Usage:** getnettotals

**Description:** Returns information about network traffic, including bytes in, bytes out, and current time.

**Result:**
```
{
  "totalbytesrecv": n,   (numeric) Total bytes received
  "totalbytessent": n,   (numeric) Total bytes sent
  "timemillis": t        (numeric) Total cpu time
}
```

**Examples:**<br/>
$ `./commercium-cli getnettotals`
```
{
  "totalbytesrecv": 9002077,
  "totalbytessent": 3030719,
  "timemillis": 1609388011946
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getnettotals", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": {
    "totalbytesrecv": 1477723,
    "totalbytessent": 776149,
    "timemillis": 1609391779798
  },
  "error": null,
  "id": "curltest"
}
```

<hr>

### getnetworkinfo

**Usage:** getnetworkinfo

**Description:** Returns an object containing various state info regarding P2P networking.

**Result:**<br/>
```
{
  "version": xxxxx,                      (numeric) the server version
  "subversion": "/MagicBean:x.y.z[-v]/", (string) the server subversion string
  "protocolversion": xxxxx,              (numeric) the protocol version
  "localservices": "xxxxxxxxxxxxxxxx",   (string) the services we offer to the network
  "timeoffset": xxxxx,                   (numeric) the time offset
  "connections": xxxxx,                  (numeric) the number of connections
  "networks": [                          (array) information per network
  {
    "name": "xxx",                       (string) network (ipv4, ipv6 or onion)
    "limited": true|false,               (boolean) is the network limited using -onlynet?
    "reachable": true|false,             (boolean) is the network reachable?
    "proxy": "host:port"                 (string) the proxy that is used for this network, or empty if none
  }
  ,...
  ],
  "relayfee": x.xxxxxxxx,                (numeric) minimum relay fee for non-free transactions in CMM/kB
  "localaddresses": [                    (array) list of local addresses
  {
    "address": "xxxx",                   (string) network address
    "port": xxx,                         (numeric) network port
    "score": xxx                         (numeric) relative score
  }
  ,...
  ]
  "warnings": "..."                      (string) any network warnings (such as alert messages)
}
```

**Examples:**<br/>
$ `./commercium-cli getnetworkinfo`
```
{
  "version": 3000450,
  "subversion": "/MagicBean:3.0.4/",
  "protocolversion": 170008,
  "localservices": "0000000000000005",
  "timeoffset": 0,
  "connections": 28,
  "networks": [
    {
      "name": "ipv4",
      "limited": false,
      "reachable": true,
      "proxy": "",
      "proxy_randomize_credentials": false
    },
    {
      "name": "ipv6",
      "limited": false,
      "reachable": true,
      "proxy": "",
      "proxy_randomize_credentials": false
    },
    {
      "name": "onion",
      "limited": true,
      "reachable": false,
      "proxy": "",
      "proxy_randomize_credentials": false
    }
  ],
  "relayfee": 0.00000100,
  "localaddresses": [
  ],
  "warnings": "WARNING: check your network connection, 7 blocks received in the last 4 hours (240 expected)"
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getnetworkinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": {
    "version": 3000450,
    "subversion": "/MagicBean:3.0.4/",
    "protocolversion": 170008,
    "localservices": "0000000000000005",
    "timeoffset": 0,
    "connections": 28,
    "networks": [
      {
        "name": "ipv4",
        "limited": false,
        "reachable": true,
        "proxy": "",
        "proxy_randomize_credentials": false
      },
      {
        "name": "ipv6",
        "limited": false,
        "reachable": true,
        "proxy": "",
        "proxy_randomize_credentials": false
      },
      {
        "name": "onion",
        "limited": true,
        "reachable": false,
        "proxy": "",
        "proxy_randomize_credentials": false
      }
    ],
    "relayfee": 1e-06,
    "localaddresses": [],
    "warnings": "WARNING: check your network connection, 7 blocks received in the last 4 hours (240 expected)"
  },
  "error": null,
  "id": "curltest"
}
```
<hr>

### getpeerinfo

**Usage:** getpeerinfo

**Description:** Returns data about each connected network node as a json array of objects.

**Result:**<br/>
```
[
  {
    "id": n,                   (numeric) Peer index
    "addr":"host:port",        (string) The ip address and port of the peer
    "addrlocal":"ip:port",     (string) local address
    "services":"xxxxxxxxxxxxxxxx",   (string) The services offered
    "lastsend": ttt,           (numeric) The time in seconds since epoch (Jan 1 1970 GMT) of the last send
    "lastrecv": ttt,           (numeric) The time in seconds since epoch (Jan 1 1970 GMT) of the last receive
    "bytessent": n,            (numeric) The total bytes sent
    "bytesrecv": n,            (numeric) The total bytes received
    "conntime": ttt,           (numeric) The connection time in seconds since epoch (Jan 1 1970 GMT)
    "timeoffset": ttt,         (numeric) The time offset in seconds
    "pingtime": n,             (numeric) ping time
    "pingwait": n,             (numeric) ping wait
    "version": v,              (numeric) The peer version, such as 170006
    "subver": "/MagicBean:x.y.z[-v]/",  (string) The string version
    "inbound": true|false,     (boolean) Inbound (true) or Outbound (false)
    "startingheight": n,       (numeric) The starting height (block) of the peer
    "banscore": n,             (numeric) The ban score
    "synced_headers": n,       (numeric) The last header we have in common with this peer
    "synced_blocks": n,        (numeric) The last block we have in common with this peer
    "inflight": [
       n,                      (numeric) The heights of blocks we're currently asking from this peer
       ...
    ]
    "whitelisted":             (boolean) true or false\n"

  }
  ,...
]
```

**Examples:**<br/>
Currently there are 30 connections, so there are 30 of these (?)<br/>

$ `./commercium-cli getpeerinfo`
```
[
  {
    "id": 2,
    "addr": "159.69.123.169:2019",
    "addrlocal": "209.181.138.85:51388",
    "services": "0000000000000005",
    "lastsend": 1608091167,
    "lastrecv": 1608091167,
    "bytessent": 143679,
    "bytesrecv": 808331,
    "conntime": 1608084909,
    "timeoffset": 0,
    "pingtime": 0.1801,
    "version": 170009,
    "subver": "/MagicBean:2.0.3/",
    "inbound": false,
    "startingheight": 998188,
    "banscore": 10,
    "synced_headers": 998289,
    "synced_blocks": 998289,
    "inflight": [
    ],
    "whitelisted": false
  },
  ...
]  
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getpeerinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    {
      "id": 1,
      "addr": "207.154.252.220:2019",
      "addrlocal": "209.181.138.85:45390",
      "services": "0000000000000005",
      "lastsend": 1609469365,
      "lastrecv": 1609469379,
      "bytessent": 53551,
      "bytesrecv": 65100,
      "conntime": 1609466423,
      "timeoffset": 0,
      "pingtime": 0.187371,
      "version": 170009,
      "subver": "/MagicBean:2.0.3/",
      "inbound": false,
      "startingheight": 1020536,
      "banscore": 0,
      "synced_headers": 1020538,
      "synced_blocks": 1020538,
      "inflight": [],
      "whitelisted": false
    }
  ],
  "error": null,
  "id": "curltest"
}
```
<hr>

### listbanned

**Usage:** listbanned

**Description:** List all banned IPs/Subnets.

**Examples:**<br/>
For examples, see [setban](#setban).

$ `./commercium-cli listbanned`
```
[
]
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listbanned", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### ping

**Usage:** ping

**Description:** Requests that a ping be sent to all other nodes, to measure ping time.

Results provided in [getpeerinfo](#getpeerinfo), pingtime and pingwait fields are decimal seconds.
Ping command is handled in queue with all other commands, so it measures processing backlog, not just network ping.

**Examples:**<br/>
$ `./commercium-cli ping`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "ping", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### setban

**Usage:** setban "ip(/netmask)" "add|remove" (bantime) (absolute)

**Description:** Attempts add or remove a IP/Subnet from the banned list.

Banned IPs may be found with [listbanned](#listbanned). All banned IPs may be cleared with [clearbanned](#clearbanned).

**Arguments:**<br/>
```
1. "ip(/netmask)" (string, required) The IP/Subnet (see [getpeerinfo](#getpeerinfo) for nodes ip) with a optional netmask (default is /32 = single ip)
2. "command"      (string, required) 'add' to add a IP/Subnet to the list, 'remove' to remove a IP/Subnet from the list
3. "bantime"      (numeric, optional) time in seconds how long (or until when if [absolute] is set) the ip is banned (0 or empty means using the default time of 24h which can also be overwritten by the -bantime startup argument)
4. "absolute"     (boolean, optional) If set, the bantime must be a absolute timestamp in seconds since epoch (Jan 1 1970 GMT)
```

**Examples:**<br/>
$ `./commercium-cli setban "192.168.0.6" "add" 86400` <br/>
$ `./commercium-cli listbanned`
```
[
  {
    "address": "192.168.0.6/255.255.255.255",
    "banned_until": 1609569606
  }
]
```
$ `./commercium-cli setban "192.168.0.0/24" "add"` <br/>
$ `./commercium-cli listbanned`
```
[
  {
    "address": "192.168.0.0/255.255.255.0",
    "banned_until": 1609571759
  }
]
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "setban", "params": ["192.168.0.6", "add" 86400] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": null,
  "error": null,
  "id": "curltest"
}
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listbanned", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    {
      "address": "192.168.0.6/255.255.255.255",
      "banned_until": 1609570332
    }
  ],
  "error": null,
  "id": "curltest"
}
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "setban", "params": ["192.168.0.6", "add" 86400] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": null,
  "error": {
    "code": -23,
    "message": "Error: IP/Subnet already banned"
  },
  "id": "curltest"
}
```
<hr>

## Rawtransactions

<hr>

### createrawtransaction

**Usage:** createrawtransaction [{"txid":"id","vout":n},...] {"address":amount,...} ( locktime ) ( expiryheight )

**Description:** Create a transaction spending the given inputs and sending to the given addresses.

Returns hex-encoded raw transaction.
Note that the transaction's inputs are not signed, and
it is not stored in the wallet or transmitted to the network.

**Arguments:**<br/>
```
1. "transactions"        (string, required) A json array of json objects
     [
       {
         "txid":"id",    (string, required) The transaction id
         "vout":n        (numeric, required) The output number
         "sequence":n    (numeric, optional) The sequence number
       }
       ,...
     ]
2. "addresses"           (string, required) a json object with addresses as keys and amounts as values
    {
      "address": x.xxx   (numeric, required) The key is the commercium address, the value is the CMM amount
      ,...
    }
3. locktime              (numeric, optional, default=0) Raw locktime. Non-0 value also locktime-activates inputs
4. expiryheight          (numeric, optional, default=nextblockheight+20) Expiry height of transaction (if Overwinter is active)
```

**Result:**<br/>
"transaction"            (string) hex string of the transaction

**Examples:**<br/>
$ `./commercium-cli createrawtransaction "[{\"txid\":\"myid\",\"vout\":0}]" "{\"address\":0.01}"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "createrawtransaction", "params": ["[{\"txid\":\"myid\",\"vout\":0}]", "{\"address\":0.01}"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### decoderawtransaction

**Usage:** decoderawtransaction "hexstring"

**Description:** Return a JSON object representing the serialized, hex-encoded transaction.

**Arguments:**<br/>
```
1. "hex"      (string, required) The transaction hex string
```

**Result:**<br/>
```
{
  "txid" : "id",        (string) The transaction id
  "overwintered" : bool   (boolean) The Overwintered flag
  "version" : n,          (numeric) The version
  "versiongroupid": "hex"   (string, optional) The version group id (Overwintered txs)
  "locktime" : ttt,       (numeric) The lock time
  "expiryheight" : n,     (numeric, optional) Last valid block height for mining transaction (Overwintered txs)
  "vin" : [               (array of json objects)
     {
       "txid": "id",    (string) The transaction id
       "vout": n,         (numeric) The output number
       "scriptSig": {     (json object) The script
         "asm": "asm",  (string) asm
         "hex": "hex"   (string) hex
       },
       "sequence": n     (numeric) The script sequence number
     }
     ,...
  ],
  "vout" : [             (array of json objects)
     {
       "value" : x.xxx,            (numeric) The value in CMM
       "n" : n,                    (numeric) index
       "scriptPubKey" : {          (json object)
         "asm" : "asm",          (string) the asm
         "hex" : "hex",          (string) the hex
         "reqSigs" : n,            (numeric) The required sigs
         "type" : "pubkeyhash",  (string) The type, eg 'pubkeyhash'
         "addresses" : [           (json array of string)
           "t12tvKAXCxZjSmdNbao16dKXC8tRWfcF5oc"   (string) commercium address
           ,...
         ]
       }
     }
     ,...
  ],
  "vjoinsplit" : [        (array of json objects, only for version >= 2)
     {
       "vpub_old" : x.xxx,         (numeric) public input value in CMM
       "vpub_new" : x.xxx,         (numeric) public output value in CMM
       "anchor" : "hex",         (string) the anchor
       "nullifiers" : [            (json array of string)
         "hex"                     (string) input note nullifier
         ,...
       ],
       "commitments" : [           (json array of string)
         "hex"                     (string) output note commitment
         ,...
       ],
       "onetimePubKey" : "hex",  (string) the onetime public key used to encrypt the ciphertexts
       "randomSeed" : "hex",     (string) the random seed
       "macs" : [                  (json array of string)
         "hex"                     (string) input note MAC
         ,...
       ],
       "proof" : "hex",          (string) the zero-knowledge proof
       "ciphertexts" : [           (json array of string)
         "hex"                     (string) output note ciphertext
         ,...
       ]
     }
     ,...
  ],
}
```

**Examples:**<br/>
$ `./commercium-cli decoderawtransaction "hexstring"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "decoderawtransaction", "params": ["hexstring"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### decodescript

**Usage:** decodescript "hex"

**Description:** Decode a hex-encoded script.

**Arguments:**<br/>
```
1. "hex"     (string) the hex encoded script
```

**Result:**<br/>
```
{
  "asm":"asm",   (string) Script public key
  "hex":"hex",   (string) hex encoded public key
  "type":"type", (string) The output type
  "reqSigs": n,    (numeric) The required signatures
  "addresses": [   (json array of string)
     "address"     (string) Commercium address
     ,...
  ],
  "p2sh","address" (string) script address
}
```

**Examples:**<br/>
$ `./commercium-cli decodescript "hexstring"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "decodescript", "params": ["hexstring"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### fundrawtransaction

**Usage:** fundrawtransaction "hexstring"

**Description:** Add inputs to a transaction until it has enough in value to meet its out value.
This will not modify existing inputs, and will add one change output to the outputs.
Note that inputs which were signed may need to be resigned after completion since in/outputs have been added.
The inputs added will not be signed, use signrawtransaction for that.

**Arguments:**<br/>
```
1. "hexstring"    (string, required) The hex string of the raw transaction
```

**Result:**<br/>
```
{
  "hex":       "value", (string)  The resulting raw transaction (hex-encoded string)
  "fee":       n,         (numeric) The fee added to the transaction
  "changepos": n          (numeric) The position of the added change output, or -1
}
"hex"             
```

**Examples:**<br/>
Create a transaction with no inputs<br/>
$ `./commercium-cli createrawtransaction "[]" "{\"myaddress\":0.01}"`

Add sufficient unsigned inputs to meet the output value<br/>
$ `./commercium-cli fundrawtransaction "rawtransactionhex"`

Sign the transaction<br/>
$ `./commercium-cli signrawtransaction "fundedtransactionhex"`

Send the transaction<br/>
$ `./commercium-cli sendrawtransaction "signedtransactionhex"`

<hr>

### getrawtransaction

**Usage:** getrawtransaction "txid" ( verbose )

**Description:** NOTE: By default this function only works sometimes. This is when the tx is in the mempool or there is an unspent output in the utxo for this transaction. To make it always work,
you need to maintain a transaction index, using the -txindex command line option.

Return the raw transaction data.

If verbose=0, returns a string that is serialized, hex-encoded data for 'txid'.<br/>
If verbose is non-zero, returns an Object with information about 'txid'.

**Arguments:**<br/>
```
1. "txid"        (string, required) The transaction id
2. verbose       (numeric, optional, default=0) If 0, return a string, other return a json object
```

**Result:**<br/>
Result (if verbose is not set or set to 0):<br/>
"data"      (string) The serialized, hex-encoded data for 'txid'

Result (if verbose > 0):<br/>
```
{
  "hex" : "data",       (string) The serialized, hex-encoded data for 'txid'
  "txid" : "id",        (string) The transaction id (same as provided)
  "version" : n,          (numeric) The version
  "locktime" : ttt,       (numeric) The lock time
  "expiryheight" : ttt,   (numeric, optional) The block height after which the transaction expires
  "vin" : [               (array of json objects)
     {
       "txid": "id",    (string) The transaction id
       "vout": n,         (numeric)
       "scriptSig": {     (json object) The script
         "asm": "asm",  (string) asm
         "hex": "hex"   (string) hex
       },
       "sequence": n      (numeric) The script sequence number
     }
     ,...
  ],
  "vout" : [              (array of json objects)
     {
       "value" : x.xxx,            (numeric) The value in CMM
       "n" : n,                    (numeric) index
       "scriptPubKey" : {          (json object)
         "asm" : "asm",          (string) the asm
         "hex" : "hex",          (string) the hex
         "reqSigs" : n,            (numeric) The required sigs
         "type" : "pubkeyhash",  (string) The type, eg 'pubkeyhash'
         "addresses" : [           (json array of string)
           "commerciumaddress"          (string) Commercium address
           ,...
         ]
       }
     }
     ,...
  ],
  "vjoinsplit" : [        (array of json objects, only for version >= 2)
     {
       "vpub_old" : x.xxx,         (numeric) public input value in CMM
       "vpub_new" : x.xxx,         (numeric) public output value in CMM
       "anchor" : "hex",         (string) the anchor
       "nullifiers" : [            (json array of string)
         "hex"                     (string) input note nullifier
         ,...
       ],
       "commitments" : [           (json array of string)
         "hex"                     (string) output note commitment
         ,...
       ],
       "onetimePubKey" : "hex",  (string) the onetime public key used to encrypt the ciphertexts
       "randomSeed" : "hex",     (string) the random seed
       "macs" : [                  (json array of string)
         "hex"                     (string) input note MAC
         ,...
       ],
       "proof" : "hex",          (string) the zero-knowledge proof
       "ciphertexts" : [           (json array of string)
         "hex"                     (string) output note ciphertext
         ,...
       ]
     }
     ,...
  ],
  "blockhash" : "hash",   (string) the block hash
  "confirmations" : n,      (numeric) The confirmations
  "time" : ttt,             (numeric) The transaction time in seconds since epoch (Jan 1 1970 GMT)
  "blocktime" : ttt         (numeric) The block time in seconds since epoch (Jan 1 1970 GMT)
}
```

**Examples:**<br/>
$ `./commercium-cli getrawtransaction "mytxid"`

$ `./commercium-cli getrawtransaction "mytxid" 1`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getrawtransaction", "params": ["mytxid", 1] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### sendrawtransaction

**Usage:** sendrawtransaction "hexstring" ( allowhighfees )

**Description:** Submits raw transaction (serialized, hex-encoded) to local node and network.

Also see createrawtransaction and signrawtransaction calls.

**Arguments:**<br/>
```
1. "hexstring"      (string, required) The hex string of the raw transaction)
2. allowhighfees    (boolean, optional, default=false) Allow high fees
```

**Result:**<br/>
"hex"             (string) The transaction hash in hex

**Examples:**<br/>
Create a transaction<br/>
$ `./commercium-cli createrawtransaction "[{\"txid\" : \"mytxid\",\"vout\":0}]" "{\"myaddress\":0.01}"`

Sign the transaction, and get back the hex<br/>
$ `./commercium-cli signrawtransaction "myhex"`

Send the transaction (signed hex)<br/>
$ `./commercium-cli sendrawtransaction "signedhex"`

As a json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "sendrawtransaction", "params": ["signedhex"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### signrawtransaction

**Usage:** signrawtransaction "hexstring" ( [{"txid":"id","vout":n,"scriptPubKey":"hex","redeemScript":"hex"},...] ["privatekey1",...] sighashtype )

**Description:** Sign inputs for raw transaction (serialized, hex-encoded).
The second optional argument (may be null) is an array of previous transaction outputs that
this transaction depends on but may not yet be in the block chain.
The third optional argument (may be null) is an array of base58-encoded private
keys that, if given, will be the only keys used to sign the transaction.

**Arguments:**<br/>
```
1. "hexstring"     (string, required) The transaction hex string
2. "prevtxs"       (string, optional) An json array of previous dependent transaction outputs
     [               (json array of json objects, or 'null' if none provided)
       {
         "txid":"id",             (string, required) The transaction id
         "vout":n,                  (numeric, required) The output number
         "scriptPubKey": "hex",   (string, required) script key
         "redeemScript": "hex",   (string, required for P2SH) redeem script
         "amount": value            (numeric, required) The amount spent
       }
       ,...
    ]
3. "privatekeys"     (string, optional) A json array of base58-encoded private keys for signing
    [                  (json array of strings, or 'null' if none provided)
      "privatekey"   (string) private key in base58-encoding
      ,...
    ]
4. "sighashtype"     (string, optional, default=ALL) The signature hash type. Must be one of
       "ALL"
       "NONE"
       "SINGLE"
       "ALL|ANYONECANPAY"
       "NONE|ANYONECANPAY"
       "SINGLE|ANYONECANPAY"
5.  "branchid"       (string, optional) The hex representation of the consensus branch id to sign with. This can be used to force signing with consensus rules that are ahead of the node's current height.
```

**Result:**<br/>
```
{
  "hex" : "value",           (string) The hex-encoded raw transaction with signature(s)
  "complete" : true|false,   (boolean) If the transaction has a complete set of signatures
  "errors" : [                 (json array of objects) Script verification errors (if there are any)
    {
      "txid" : "hash",           (string) The hash of the referenced, previous transaction
      "vout" : n,                (numeric) The index of the output to spent and used as input
      "scriptSig" : "hex",       (string) The hex-encoded signature script
      "sequence" : n,            (numeric) Script sequence number
      "error" : "text"           (string) Verification or signing error related to the input
    }
    ,...
  ]
}
```

**Examples:**<br/>
$ `./commercium-cli signrawtransaction "myhex"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "signrawtransaction", "params": ["myhex"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

## Util

<hr>

### createmultisig

**Usage:** createmultisig nrequired ["key",...]

**Description:** Creates a multi-signature address with n signature of m keys required.
It returns a json object with the address and redeemScript.

**Arguments:**<br/>
```
1. nrequired      (numeric, required) The number of required signatures out of the n keys or addresses.
2. "keys"       (string, required) A json array of keys which are Commercium addresses or hex-encoded public keys
     [
       "key"    (string) Commercium address or hex-encoded public key
       ,...
     ]
```

**Result:**<br/>
```
{
  "address":"multisigaddress",  (string) The value of the new multisig address.
  "redeemScript":"script"       (string) The string value of the hex-encoded redemption script.
}
```

**Examples:**<br/>
Create a multisig address from 2 addresses<br/>
$ `./commercium-cli createmultisig 2 "[\"t16sSauSf5pF2UkUwvKGq4qjNRzBZYqgEL5\",\"t171sgjn4YtPu27adkKGrdDwzRTxnRkBfKV\"]"`

As a json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "createmultisig", "params": [2, "[\"t16sSauSf5pF2UkUwvKGq4qjNRzBZYqgEL5\",\"t171sgjn4YtPu27adkKGrdDwzRTxnRkBfKV\"]"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### estimatefee

**Usage:** estimatefee nblocks

**Description:** Estimates the approximate fee per kilobyte
needed for a transaction to begin confirmation within nblocks blocks.

**Arguments:**<br/>
```
1. nblocks     (numeric)
```

**Result:**<br/>
n :    (numeric) estimated fee-per-kilobyte

-1.0 is returned if not enough transactions and blocks have been observed to make an estimate.

**Examples:**<br/>
$ `./commercium-cli estimatefee 6`
```
-1
```
$ `./commercium-cli estimatefee 10000`
```
-1
```

<hr>

### estimatepriority

**Usage:** estimatepriority nblocks

**Description:** Estimates the approximate priority
a zero-fee transaction needs to begin confirmation
within nblocks blocks.

**Arguments:**<br/>
```
1. nblocks     (numeric)
```

**Result:**<br/>
n :    (numeric) estimated priority

-1.0 is returned if not enough transactions and
blocks have been observed to make an estimate.

**Examples:**<br/>
$ `./commercium-cli estimatepriority 6`
```
-1
```

<hr>

### validateaddress

**Usage:** validateaddress "commerciumaddress"

**Description:** Return information about the given Commercium address.

**Arguments:**<br/>
```
1. "commerciumaddress"     (string, required) The Commercium address to validate
```

**Result:**<br/>
```
{
  "isvalid" : true|false,         (boolean) If the address is valid or not. If not, this is the only property returned.
  "address" : "commerciumaddress",   (string) The Commercium address validated
  "scriptPubKey" : "hex",       (string) The hex encoded scriptPubKey generated by the address
  "ismine" : true|false,          (boolean) If the address is yours or not
  "isscript" : true|false,        (boolean) If the key is a script
  "pubkey" : "publickeyhex",    (string) The hex value of the raw public key
  "iscompressed" : true|false,    (boolean) If the address is compressed
  "account" : "account"         (string) DEPRECATED. The account associated with the address, "" is the default account
}
```

**Examples:**<br/>
$ `./commercium-cli validateaddress "CeZ5jYCWN8kZ4nbj5MDrgq633M9dyjYtTm"`
```
{
  "isvalid": true,
  "address": "CeZ5jYCWN8kZ4nbj5MDrgq633M9dyjYtTm",
  "scriptPubKey": "76a914f24e2a844235a19984499e04327fa695a1b1861f88ac",
  "ismine": true,
  "iswatchonly": false,
  "isscript": false,
  "pubkey": "0279c65c43df58b24155de3ea665c974237017e53588cb444d6bfcde9b2f1d5662",
  "iscompressed": true,
  "account": ""
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "validateaddress", "params": ["1PSSGeFHDnKNxiEyFrD1wcEaHr9hrQDDWc"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### verifymessage

**Usage:** verifymessage "commerciumaddress" "signature" "message"

**Description:** Verify a signed message

**Arguments:**<br/>
```
1. "commerciumaddress"    (string, required) The Commercium address to use for the signature.
2. "signature"       (string, required) The signature provided by the signer in base 64 encoding (see signmessage).
3. "message"         (string, required) The message that was signed.
```

**Result:**<br/>
true|false   (boolean) If the signature is verified or not.

**Examples:**<br/>
Unlock the wallet for 30 seconds<br/>
$ `./commercium-cli walletpassphrase "mypassphrase" 30`

Create the signature<br/>
$ `./commercium-cli signmessage "t14oHp2v54vfmdgQ3v3SNuQga8JKHTNi2a1" "my message"`

Verify the signature<br/>
$ `./commercium-cli verifymessage "t14oHp2v54vfmdgQ3v3SNuQga8JKHTNi2a1" "signature" "my message"`

As json rpc<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "verifymessage", "params": ["t14oHp2v54vfmdgQ3v3SNuQga8JKHTNi2a1", "signature", "my message"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_validateaddress

**Usage:** z_validateaddress "zaddr"

**Description:** Return information about the given z address.

**Arguments:**<br/>
```
1. "zaddr"     (string, required) The z address to validate
```

**Result:**<br/>
```
{
  "isvalid" : true|false,      (boolean) If the address is valid or not. If not, this is the only property returned.
  "address" : "zaddr",         (string) The z address validated
  "type" : "xxxx",             (string) "sprout" or "sapling"
  "ismine" : true|false,       (boolean) If the address is yours or not
  "payingkey" : "hex",         (string) [sprout] The hex value of the paying key, a_pk
  "transmissionkey" : "hex",   (string) [sprout] The hex value of the transmission key, pk_enc
  "diversifier" : "hex",       (string) [sapling] The hex value of the diversifier, d
  "diversifiedtransmissionkey" : "hex", (string) [sapling] The hex value of pk_d
}
```

**Examples:**<br/>
$ `./commercium-cli z_validateaddress "zcWsmqT4X2V4jgxbgiCzyrAfRT1vi1F4sn7M5Pkh66izzw8Uk7LBGAH3DtcSMJeUb2pi3W4SQF8LMKkU2cUuVP68yAGcomL"`
```
{
  "isvalid": true,
  "address": "zcWsmqT4X2V4jgxbgiCzyrAfRT1vi1F4sn7M5Pkh66izzw8Uk7LBGAH3DtcSMJeUb2pi3W4SQF8LMKkU2cUuVP68yAGcomL",
  "type": "sprout",
  "payingkey": "f5bb3c888ccc9831e3f6ba06e7528e26a312eec3acc1823be8918b6a3a5e20ad",
  "transmissionkey": "7a58c7132446564e6b810cf895c20537b3528357dc00150a8e201f491efa9c1a",
  "ismine": false
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_validateaddress", "params": ["zcWsmqT4X2V4jgxbgiCzyrAfRT1vi1F4sn7M5Pkh66izzw8Uk7LBGAH3DtcSMJeUb2pi3W4SQF8LMKkU2cUuVP68yAGcomL"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

## Wallet

<hr>

### addmultisigaddress

**Usage:** addmultisigaddress nrequired ["key",...] ( "account" )

**Description:** Add a nrequired-to-sign multisignature address to the wallet.
Each key is a Commercium address or hex-encoded public key.
If 'account' is specified (DEPRECATED), assign address to that account.

**Arguments:**<br/>
```
1. nrequired        (numeric, required) The number of required signatures out of the n keys or addresses.
2. "keysobject"   (string, required) A json array of Commercium addresses or hex-encoded public keys
     [
       "address"  (string) Commercium address or hex-encoded public key
       ...,
     ]
3. "account"      (string, optional) DEPRECATED. If provided, MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
```

**Result:**<br/>
"commerciumaddress"  (string) A Commercium address associated with the keys.

**Examples:**<br/>

Add a multisig address from 2 addresses<br/>
$ `./commercium-cli addmultisigaddress 2 "[\"t16sSauSf5pF2UkUwvKGq4qjNRzBZYqgEL5\",\"t171sgjn4YtPu27adkKGrdDwzRTxnRkBfKV\"]"`

As json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "addmultisigaddress", "params": [2, "[\"t16sSauSf5pF2UkUwvKGq4qjNRzBZYqgEL5\",\"t171sgjn4YtPu27adkKGrdDwzRTxnRkBfKV\"]"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### backupwallet

**Usage:** backupwallet "destination"

**Description:** Safely copies wallet.dat to destination filename

If exportdir is not set then you will receive the error:<br/>
>Cannot backup wallet until the -exportdir option has been set

There are two ways to fix this:<br/>
>1) Restart commerciumd as "commerciumd -exportdir=/home/myusername/mydirectory"<br/>
>2) Edit commercium.conf to set exportdir to the directory you want to hold the wallet backups:<br/>
>exportdir=/home/myusername/mydirectory<br/>
>Save and then restart commerciumd

**Arguments:**<br/>
```
1. "destination"   (string, required) The destination filename, saved in the directory set by -exportdir option.
```

**Result:**<br/>
```
"path"             (string) The full path of the destination file
```

**Examples:**<br/>

`> /commercium-cli backupwallet "backupdata"`

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "backupwallet", "params": ["backupdata"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### dumpprivkey

**Usage:** dumpprivkey "t-addr"

**Description:** Reveals the private key corresponding to 't-addr'.
Then the importprivkey can be used with this output

**Arguments:**<br/>
```
1. "t-addr"   (string, required) The transparent address for the private key
```

**Result:**<br/>
"key"         (string) The private key

**Examples:**<br/>

$ `./commercium-cli dumpprivkey "myaddress"`

$ `./commercium-cli importprivkey "mykey"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "dumpprivkey", "params": ["myaddress"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### dumpwallet
**Usage:** dumpwallet "filename"

**Description:** Dumps caddr wallet keys in a human-readable format.  Overwriting an existing file is not permitted.

**Arguments:**<br/>
```
1. "filename"    (string, required) The filename, saved in folder set by commerciumd -exportdir option
```

**Result:**<br/>
"path"           (string) The full path of the destination file

**Examples:**<br/>

$ `./commercium-cli dumpwallet "test"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "dumpwallet", "params": ["test"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### encryptwallet

**Usage:** encryptwallet "passphrase"

**Description:** Encrypts the wallet with 'passphrase'. 

This is for first time encryption.
After this, any calls that interact with private keys such as sending or signing
will require the passphrase to be set prior the making these calls.
Use the walletpassphrase call for this, and then walletlock call.
If the wallet is already encrypted, use the walletpassphrasechange call.
Note that this will shutdown the server.

WARNING: encryptwallet is disabled.
To enable it, restart commerciumd with the -experimentalfeatures and
-developerencryptwallet commandline options, or add these two lines
to the commercium.conf file:

```
experimentalfeatures=1
developerencryptwallet=1
```
**Arguments:**<br/>
```
1. "passphrase"    (string) The pass phrase to encrypt the wallet with. It must be at least 1 character, but should be long.
```

**Examples:**<br/>

Encrypt you wallet<br/>
$ `./commercium-cli encryptwallet "my pass phrase"`

Now set the passphrase to use the wallet, such as for signing or sending Commercium<br/>
$ `./commercium-cli walletpassphrase "my pass phrase"`

Now we can so something like sign<br/>
$ `./commercium-cli signmessage "commerciumaddress" "test message"`

Now lock the wallet again by removing the passphrase<br/>
$ `./commercium-cli walletlock`

As a json rpc call<br/>
`$ curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "encryptwallet", "params": ["my pass phrase"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getaccount

**Usage:** getaccount "commerciumaddress"

**Description:** DEPRECATED. Returns the account associated with the given address.
NOTE: The default account "" is always returned.

**Arguments:**<br/>
```
1. "commerciumaddress"  (string, required) The Commercium address for account lookup.
```

**Result:**<br/>
""        (string) the account address

**Examples:**<br/>

`> commercium-cli getaccount "CLpzRMSUgwpuqJeg3b16ca6h31HLtx83Au"`

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaccount", "params": ["CLpzRMSUgwpuqJeg3b16ca6h31HLtx83Au"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getaccountaddress

**Usage:** getaccountaddress ""

**Description:** DEPRECATED. Returns the current Commercium address for receiving payments to this account.

**Arguments:**<br/>
```
1. "account"       (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error. Not passing the empty string will result in an error.
```

**Result:**<br/>
"commerciumaddress"   (string) The account Commercium address

**Examples:**<br/>

`> commercium-cli getaccountaddress`
```
error code: -1
error message:
[displays this help message]
```
`> commercium-cli getaccountaddress ""`
```
C3MLbcatx81Ug3AuSzR6h16wHuqJeg3pLp
```

`> commercium-cli getaccountaddress "myaccount"`
```
error code: -11
error message:
Accounts are unsupported
```

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaccountaddress", "params": [""] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": "C3MLbcatx81Ug3AuSzR6h16wHuqJeg3pLp",se
  "error": null,
  "id": "curltest"
}
```
<hr>

### getaddressesbyaccount

**Usage:** getaddressesbyaccount "account"

**Description:** DEPRECATED. Returns the list of addresses for the given account.

NOTE: This is actually useful, with an empty string as an argument it will return all caddrs associated with the account

**Arguments:**<br/>
```
1. "account"  (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
```

**Result:**<br/>
```
[                     (json array of string)
  "commerciumaddress"  (string) a Commercium address associated with the given account
  ,...
]
```

**Examples:**<br/>

$ `./commercium-cli getaddressesbyaccount ""`
```
[
  "CKLMnEJawT39keuGPDeLtLjLhYv3e374oG",
  "Cfk1wq55KCq25FQWkbae7pWK8qan6fqVZf"
]
```


$ `./commercium-cli getaddressesbyaccount "tabby"`
```
error code: -11
error message:
Accounts are unsupported
```

`$ curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getaddressesbyaccount", "params": ["tabby"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getbalance

**Usage:** getbalance ( "" minconf includeWatchonly )

**Description:** Returns the server's total available balance.

**Arguments:**<br/>
```
1. ""               (string, optional) DEPRECATED. If provided, it MUST be set to the empty string "" or to the string "*", either of which will give the total available balance. Passing any other string will result in an error.
2. minconf          (numeric, optional, default=1) Only include transactions confirmed at least this many times.
3. includeWatchonly (bool, optional, default=false) Also include balance in watchonly addresses (see 'importaddress')
```

**Result:**<br/>
amount              (numeric) The total amount in CMM received for this account.

**Examples:**<br/>
The total amount in the wallet<br/>
`> commercium-cli getbalance`<br/>
```
11460.50512376
```

The total amount in the wallet at least 5 blocks confirmed<br/>
`> commercium-cli getbalance "*" 5`<br/>
```
11460.50512376
```

As a json rpc call<br/>
`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getbalance", "params": ["*", 5] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### getnewaddress

**Usage:** getnewaddress

**Description:** Returns a new Commercium address for receiving payments.

**Result:**<br/>
    "commerciumaddress" (string) The new Commercium address

**Examples:**<br/>
`> commercium-cli getnewaddress`
```
CoUcsya5AeQhd6qkg5pksuUQD6BzV26Nwr
```


`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getnewaddress", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": "CMTuhoHUkLp9pSizQVtpBW3RFaV9a85AfS",
  "error": null,
  "id": "curltest"
}
```

<hr>

### getrawchangeaddress

**Usage:** getrawchangeaddress

**Description:** Returns a new Commercium address, for receiving change.
This is for use with raw transactions, NOT normal use.

**Result:**<br/>
"address"    (string) The address

**Examples:**<br/>
`> commercium-cli getrawchangeaddress`
```
CYcjZRVHq4cCYVUz9PtYb93xyRo2QdN4Aj
```

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getrawchangeaddress", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": "CYcjZRVHq4cCYVUz9PtYb93xyRo2QdN4Aj",
  "error": null,
  "id": "curltest"
}
```
<hr>

### getreceivedbyaccount

**Usage:** getreceivedbyaccount "" ( minconf )

**Description:** DEPRECATED. Returns the total amount received by addresses with <account> in transactions with at least [minconf] confirmations.

**Arguments:**<br/>
```
1. ""             (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
2. minconf        (numeric, optional, default=1) Only include transactions confirmed at least this many times.
```

**Result:**<br/>
amount            (numeric) The total amount in CMM received for this account.

**Examples:**<br/>

Amount received by the default account with at least 1 confirmation<br/>
`> commercium-cli getreceivedbyaccount ""`
```
73322.34693031
```

`> commercium-cli getreceivedbyaccount "tabby" 0`
```
error code: -11
error message:
Accounts are unsupported
```

As a json rpc call<br>
`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getreceivedbyaccount", "params": ["", 6] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": 7370819.48190195,
  "error": null,
  "id": "curltest"
}
```
<hr>

### getreceivedbyaddress

**Usage:** getreceivedbyaddress "commerciumaddress" ( minconf )

**Description:** Returns the total amount received by the given Commercium address in transactions with at least minconf confirmations.

**Arguments:**<br/>
```
1. "commerciumaddress"  (string, required) The Commercium address for transactions.
2. minconf             (numeric, optional, default=1) Only include transactions confirmed at least this many times.
```

**Result:**<br/>
amount   (numeric) The total amount in CMM received at this address.

**Examples:**<br/>
The amount from transactions with at least 1 confirmation<br/>
$ `./commercium-cli getreceivedbyaddress "CiZw9wUhZYnipXZL3QnZfX98boFozvACM4"`
```
1996.84062814
```

The amount including unconfirmed transactions, zero confirmations<br/>
$ `./commercium-cli getreceivedbyaddress "CiZw9wUhZYnipXZL3QnZfX98boFozvACM4" 0`
```
1996.84062814
```

The amount with at least 6 confirmations, very safe<br/>
$ `./commercium-cli getreceivedbyaddress "CiZw9wUhZYnipXZL3QnZfX98boFozvACM4" 6`
```
1996.84062814
```

As a json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getreceivedbyaddress", "params": ["CiZw9wUhZYnipXZL3QnZfX98boFozvACM4", 6] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### gettransaction

**Usage:** gettransaction "txid" ( includeWatchonly )

**Description:** Get detailed information about in-wallet transaction

**Arguments:**<br/>
```
1. "txid"                    (string, required) The transaction id
2. "includeWatchonly"        (bool, optional,default=false) Whether to include watchonly addresses in balance calculation and details[]
```

**Result:**<br/>
```
{
  "amount" : x.xxx,          (numeric) The transaction amount in CMM
  "confirmations" : n,       (numeric) The number of confirmations
  "blockhash" : "hash",      (string) The block hash
  "blockindex" : xx,         (numeric) The block index
  "blocktime" : ttt,         (numeric) The time in seconds since epoch (1 Jan 1970 GMT)
  "txid" : "transactionid",  (string) The transaction id.
  "time" : ttt,              (numeric) The transaction time in seconds since epoch (1 Jan 1970 GMT)
  "timereceived" : ttt,      (numeric) The time received in seconds since epoch (1 Jan 1970 GMT)
  "details" : [
    {
      "account" : "accountname",        (string) DEPRECATED. The account name involved in the transaction, can be "" for the default account.
      "address" : "commerciumaddress",  (string) The Commercium address involved in the transaction     
      "category" : "send|receive",      (string) The category, either 'send' or 'receive'                  
      "amount" : x.xxx                  (numeric) The amount in CMM
      "vout" : n,                       (numeric) the vout value
    }
    ,...
  ],
  "vjoinsplit" : [
    {
      "anchor" : "treestateref",        (string) Merkle root of note commitment tree
      "nullifiers" : [ string, ... ]    (string) Nullifiers of input notes
      "commitments" : [ string, ... ]   (string) Note commitments for note outputs
      "macs" : [ string, ... ]          (string) Message authentication tags
      "vpub_old" : x.xxx                (numeric) The amount removed from the transparent value pool
      "vpub_new" : x.xxx,               (numeric) The amount added to the transparent value pool
    }
    ,...
  ],
  "hex" : "data"                        (string) Raw data for transaction
}
```

**Examples:**<br/>
`> commercium-cli gettransaction 244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff`
```
{
  "amount": 1.80000000,
  "confirmations": 271,
  "generated": true,
  "blockhash": "0000010c1e740d86910d4fb495bec51c88d19a04d88e9134d95e46649b1726f9",
  "blockindex": 0,
  "blocktime": 1608308955,
  "expiryheight": 0,
  "txid": "244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff",
  "walletconflicts": [
  ],
  "time": 1608308955,
  "timereceived": 1608308994,
  "vjoinsplit": [
  ],
  "details": [
    {
      "account": "",
      "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
      "category": "generate",
      "amount": 1.80000000,
      "vout": 1,
      "size": 252
    }
  ],
  "hex": "0400008085202f89010000000000000000000000000000000000000000000000000000000000000000ffffffff2e039a490f00434d4d20526170746f7220506f6f6c20687474703a2f2f636d6d2e726170746f72706f6f6c2e6f7267ffffffff0400e6df0c000000001976a91478115c572a4a3968453b183c14c6d8f1a32eb34688ac0095ba0a000000001976a914064feec236a6897e6519a1a04aa3700a033d11ef88ac80841e00000000001976a9143adb00cb0a125701daa95eeb29996543d124b15e88ac80841e00000000001976a9146c3b0f68770acbd6fdd8cf155151821b04a6512c88ac00000000000000000000000000000000000000"
}
```

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "gettransaction", "params": ["244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": {
    "amount": 1.8,
    "confirmations": 32050,
    "generated": true,
    "blockhash": "0000010c1e740d86910d4fb495bec51c88d19a04d88e9134d95e46649b1726f9",
    "blockindex": 0,
    "blocktime": 1608308955,
    "expiryheight": 0,
    "txid": "244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff",
    "walletconflicts": [],
    "time": 1608308955,
    "timereceived": 1608308994,
    "vjoinsplit": [],
    "details": [
      {
        "account": "",
        "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
        "category": "generate",
        "amount": 1.8,
        "vout": 1,
        "size": 252
      }
    ],
    "hex": "0400008085202f89010000000000000000000000000000000000000000000000000000000000000000ffffffff2e039a490f00434d4d20526170746f7220506f6f6c20687474703a2f2f636d6d2e726170746f72706f6f6c2e6f7267ffffffff0400e6df0c000000001976a91478115c572a4a3968453b183c14c6d8f1a32eb34688ac0095ba0a000000001976a914064feec236a6897e6519a1a04aa3700a033d11ef88ac80841e00000000001976a9143adb00cb0a125701daa95eeb29996543d124b15e88ac80841e00000000001976a9146c3b0f68770acbd6fdd8cf155151821b04a6512c88ac00000000000000000000000000000000000000"
  },
  "error": null,
  "id": "curltest"
}
```
<hr>

### getunconfirmedbalance

**Usage:** getunconfirmedbalance

**Description:** Returns the server's total unconfirmed balance

**Examples:**<br/>

$ `./commercium-cli getunconfirmedbalance`<br/>
```
0.00000000
```

<hr>

### getwalletinfo

**Usage:** getwalletinfo

**Description:** Returns an object containing various wallet state info.

**Result:**<br/>
```
{
  "walletversion": xxxxx,     (numeric) the wallet version
  "balance": xxxxxxx,         (numeric) the total confirmed balance of the wallet in CMM
  "unconfirmed_balance": xxx, (numeric) the total unconfirmed balance of the wallet in CMM
  "immature_balance": xxxxxx, (numeric) the total immature balance of the wallet in CMM
  "txcount": xxxxxxx,         (numeric) the total number of transactions in the wallet
  "keypoololdest": xxxxxx,    (numeric) the timestamp (seconds since GMT epoch) of the oldest pre-generated key in the key pool
  "keypoolsize": xxxx,        (numeric) how many new keys are pre-generated
  "unlocked_until": ttt,      (numeric) the timestamp in seconds since epoch (midnight Jan 1 1970 GMT) that the wallet is unlocked for transfers, or 0 if the wallet is locked
  "paytxfee": x.xxxx,         (numeric) the transaction fee configuration, set in CMM/kB
  "seedfp": "uint256",        (string) the BLAKE2b-256 hash of the HD seed
}
```

**Examples:**<br/>

$ `./commercium-cli getwalletinfo`
```
{
  "walletversion": 60000,
  "balance": 11541.50512376,
  "unconfirmed_balance": 0.00000000,
  "immature_balance": 79.20000000,
  "txcount": 128883,
  "keypoololdest": 1546495732,
  "keypoolsize": 101,
  "paytxfee": 0.00000000,
  "seedfp": "202e6775cb4a90aa558a4baa5b58d1c377876b7cb53188fd7b1c83a7c2d081fa"
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getwalletinfo", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### importaddress

**Usage:** importaddress "address" ( "label" rescan )

**Description:** Adds an address or script (in hex) that can be watched as if it were in your wallet but cannot be used to spend.

**Arguments:**<br/>
```
1. "address"          (string, required) The address
2. "label"            (string, optional, default="") An optional label
3. rescan             (boolean, optional, default=true) Rescan the wallet for transactions
```

Note: This call can take minutes to complete if rescan is true.

**Examples:**<br/>
Import an address with rescan<br/>
$ `./commercium-cli importaddress "myaddress"`

Import using a label without rescan<br/>
$ `./commercium-cli importaddress "myaddress" "testing" false`

As a JSON-RPC call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "importaddress", "params": ["myaddress", "testing", false] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### importprivkey

**Usage:** importprivkey "commerciumprivkey" ( "label" rescan )

**Description:** Adds a private key (as returned by dumpprivkey) to your wallet.

**Arguments:**<br/>
```
1. "commerciumprivkey"   (string, required) The private key (see dumpprivkey)
2. "label"            (string, optional, default="") An optional label
3. rescan               (boolean, optional, default=true) Rescan the wallet for transactions
```

Note: This call can take minutes to complete if rescan is true.

**Examples:**<br/>

Dump a private key<br/>
$ `./commercium-cli dumpprivkey "myaddress"`

Import the private key with rescan<br/>
$ `./commercium-cli importprivkey "mykey"`

Import using a label and without rescan<br/>
$ `./commercium-cli importprivkey "mykey" "testing" false`

As a JSON-RPC call
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "importprivkey", "params": ["mykey", "testing", false] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### importwallet

**Usage:** importwallet "filename"

**Description:** Imports caddr keys from a wallet dump file (see dumpwallet).

**Arguments:**<br/>
```
1. "filename"    (string, required) The wallet file
```

**Examples:**<br/>

Dump the wallet<br/>
$ `./commercium-cli dumpwallet "nameofbackup"`

Import the wallet<br/>
$ `./commercium-cli importwallet "path/to/exportdir/nameofbackup"`

Import using the json rpc call<br/>
 `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "importwallet", "params": ["path/to/exportdir/nameofbackup"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### keypoolrefill

**Usage:** keypoolrefill ( newsize )

**Description:** Fills the keypool.

**Arguments:**<br/>
```
1. newsize     (numeric, optional, default=100) The new keypool size
```

**Examples:**<br/>

$ `./commercium-cli keypoolrefill`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "keypoolrefill", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### listaccounts

**Usage:** listaccounts ( minconf includeWatchonly)

**Description:** DEPRECATED. Returns Object that has account names as keys, account balances as values.

**Arguments:**<br/>```
```
1. minconf          (numeric, optional, default=1) Only include transactions with at least this many confirmations
2. includeWatchonly (bool, optional, default=false) Include balances in watchonly addresses (see 'importaddress')
```

**Result:**<br/>
```
{                      (json object where keys are account names, and values are numeric balances
  "account": x.xxx,  (numeric) The property name is the account name, and the value is the total balance for the account.
  ...
}
```

**Examples:**<br/>

List account balances where there at least 1 confirmation<br/>
$ `./commercium-cli listaccounts`
```
{
  "": 10873.70562376,
  "yes": 0.00000000
}
```

List account balances including zero confirmation transactions<br/>
$ `./commercium-cli listaccounts 0`

List account balances for 6 or more confirmations<br/>
$ `./commercium-cli listaccounts 6`

As json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listaccounts", "params": [6] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

## listaddressgroupings

**Usage:** listaddressgroupings

**Description:** Lists groups of addresses which have had their common ownership
made public by common use as inputs or as the resulting change in past transactions

**Result:**<br/>
```
[
  [
    [
      "commerciumaddress",     (string) The commercium address
      amount,                  (numeric) The amount in CMM
      "account"                (string, optional) The account (DEPRECATED)
    ]
    ,...
  ]
  ,...
]
```

**Examples:**<br/>
`> commercium-cli listaddressgroupings`
```
[
  [
    [
      "CpfKLDz3UWvDXHAFE7ofmM1PdPyNRwbGa",
      24.50438736,
      ""
    ]
  ],
  [
    [
      "CxuyfUhw8Ju9yCKeSCsj3VncGh1GXBge",
      0.00000000,
      ""
    ]
  ],
 ...
]
```

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listaddressgroupings", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    [
      [
        "CpfKLDz3UWvDXHAFE7ofmM1PdPyNRwbGa",
        24.50438736,
        ""
      ]
    ],
    [
      [
        "CxuyfUhw8Ju9yCKeSCsj3VncGh1GXBge",
        0,
        ""
      ]
    ],
    ...
  ],
  "error": null,
  "id": "curltest"
}

```

<hr>

### listlockunspent

**Usage:** listlockunspent

**Description:** Returns list of temporarily unspendable outputs.
See the [lockunspent](#lockunspent) call to lock and unlock transactions for spending.

**Result:**<br/>
```
[
  {
    "txid" : "transactionid",     (string) The transaction id locked
    "vout" : n                      (numeric) The vout value
  }
  ,...
]
```

**Examples:**<br/>
List unspent transactions<br/>

`> commercium-cli listunspent`
```
[
  {
    "txid": "cd0dc7a93cf366affe5e8e274b37744c9f7c8ef56beb01cebbbd02f77747a700",
    "vout": 1,
    "generated": true,
    "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
    "account": "",
    "scriptPubKey": "76a914064feec236a6897e6519a1a04aa3700a033d11ef88ac",
    "amount": 1.80000000,
    "confirmations": 353,
    "spendable": true
  },
  ...
]
```

Lock an unspent transaction<br/>

`> commercium-cli lockunspent false \"[{\"txid\":\"cd0dc7a93cf366affe5e8e274b37744c9f7c8ef56beb01cebbbd02f77747a700\",\"vout\":1}]\"`
```
true
```

List the locked transactions<br/>

$ `./commercium-cli listlockunspent`
```
[
  {
    "txid": "cd0dc7a93cf366affe5e8e274b37744c9f7c8ef56beb01cebbbd02f77747a700",
    "vout": 0
  },
[
```

Unlock the transaction again<br/>

`> commercium-cli lockunspent true \"[{\"txid\":\"cd0dc7a93cf366affe5e8e274b37744c9f7c8ef56beb01cebbbd02f77747a700\",\"vout\":1}]\"`
```
true
```

As a json rpc call<br/>
`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listlockunspent", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    {
      "txid": "cd0dc7a93cf366affe5e8e274b37744c9f7c8ef56beb01cebbbd02f77747a700",
      "vout": 0
    }
  ],
  "error": null,
  "id": "curltest"
}
```
<hr>

### listreceivedbyaccount

**Usage:** listreceivedbyaccount ( minconf includeempty includeWatchonly)

**Description:** DEPRECATED. List balances by account.

**Arguments:**<br/>
```
1. minconf          (numeric, optional, default=1) The minimum number of confirmations before payments are included.
2. includeempty     (boolean, optional, default=false) Whether to include accounts that haven't received any payments.
3. includeWatchonly (boolean, optional, default=false) Whether to include watchonly addresses (see 'importaddress').
```

**Result:**<br/>
```
[
  {
    "involvesWatchonly" : true, (boolean) Only returned if imported addresses were involved in transaction
    "account" : "accountname",  (string) The account name of the receiving account
    "amount" : x.xxx,           (numeric) The total amount received by addresses with this account
    "confirmations" : n         (numeric) The number of confirmations of the most recent transaction included
  }
  ,...
]
```

**Examples:**<br/>
`> commercium-cli listreceivedbyaccount`
```
[
  {
    "account": "",
    "amount": 7333.14643031,
    "confirmations": 748
  }
]
```

`> commercium-cli listreceivedbyaccount 6 true`
```
[
  {
    "account": "",
    "amount": 7334613.14643031,
    "confirmations": 748
  },
  {
    "account": "yes",
    "amount": 0.00000000,
    "confirmations": 0
  }
]
```

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listreceivedbyaccount", "params": [6, true, true] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    {
      "account": "",
      "amount": 7371946.28170195,
      "confirmations": 895
    },
    {
      "account": "yes",
      "amount": 0,
      "confirmations": 0
    }
  ],
  "error": null,
  "id": "curltest"
}
```
<hr>

### listreceivedbyaddress

**Usage:** listreceivedbyaddress ( minconf includeempty includeWatchonly)

**Description:** List balances by receiving address.

**Arguments:**<br/>
```
1. minconf       (numeric, optional, default=1) The minimum number of confirmations before payments are included.
2. includeempty  (numeric, optional, default=false) Whether to include addresses that haven't received any payments.
3. includeWatchonly (bool, optional, default=false) Whether to include watchonly addresses (see 'importaddress').
```

**Result:**<br/>
```
[
  {
    "involvesWatchonly" : true,      (bool) Only returned if imported addresses were involved in transaction
    "address" : "receivingaddress",  (string) The receiving address
    "account" : "accountname",       (string) DEPRECATED. The account of the receiving address. The default account is "".
    "amount" : x.xxx,                (numeric) The total amount in CMM received by the address
    "confirmations" : n              (numeric) The number of confirmations of the most recent transaction included
  }
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli listreceivedbyaddress`
```
[
  {
    "address": "CeZ5jYCWN8kZ4nbj5MDrgq633M9dyjYtTm",
    "account": "",
    "amount": 100000.00000000,
    "confirmations": 12334,
    "txids": [
      "e8e64abe0738aa8bd63314b43e984c824be96519b3f64f8c1e4193229bb0719b"
    ]
  },
  {
    "address": "CexRCFvXv6VjideWEnAJcSUkqBCV5yiAwf",
    "account": "",
    "amount": 100000.00000000,
    "confirmations": 839832,
    "txids": [
      "78af4be71aac928e4cc74f59ef8dd26fa784ece2aa59012ead6bcdb9a17c58ca"
    ]
  }
]
```

$ `./commercium-cli listreceivedbyaddress 6 true`
```
[
  {
    "address": "CfRq4a9UD3EKssErTBHzaqdwLMw62N5448",
    "account": "",
    "amount": 1257.70539129,
    "confirmations": 993625,
    "txids": [
      "a3071adfabd2b6e5b80628b2dbd34cd96ad8d0e94519cf3a42503c111643cc08",
      "be4a80022d1b75a322e68939f9e8dec11920c286e4e42a0b24fc61ca60569333",
      "c7a899539caafe50a14cc2e77af2cc9d2a43212e10d9c59e9591cb3c9e3e7f3f"
    ]
  },
  {
    "address": "Cfk1wq55KCq25FQWkbae7pWK8qan6fqVZf",
    "account": "",
    "amount": 0.00000000,
    "confirmations": 0,
    "txids": [
    ]
  }
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listreceivedbyaddress", "params": [6, true, true] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### listsinceblock

**Usage:** listsinceblock ( "blockhash" target-confirmations includeWatchonly)

**Description:** Get all transactions in blocks since block [blockhash], or all transactions if omitted

**Arguments:**<br/>
```
1. "blockhash"            (string, optional) The block hash to list transactions since
2. target-confirmations:  (numeric, optional) The confirmations required, must be 1 or more
3. includeWatchonly:      (bool, optional, default=false) Include transactions to watchonly addresses (see 'importaddress')
```

**Result:**<br/>
```
{
  "transactions": [
    "account":"accountname",       (string) DEPRECATED. The account name associated with the transaction. Will be "" for the default account.
    "address":"commerciumaddress", (string) The Commercium address of the transaction. Not present for move transactions (category = move).
    "category":"send|receive",     (string) The transaction category. 'send' has negative amounts, 'receive' has positive amounts.
    "amount": x.xxx,               (numeric) The amount in CMM. This is negative for the 'send' category, and for the 'move' category for moves outbound. It is positive for the 'receive' category, and for the 'move' category for inbound funds.
    "vout" : n,               (numeric) the vout value
    "fee": x.xxx,             (numeric) The amount of the fee in CMM. This is negative and only available for the 'send' category of transactions.
    "confirmations": n,       (numeric) The number of confirmations for the transaction. Available for 'send' and 'receive' category of transactions.
    "blockhash": "hashvalue",     (string) The block hash containing the transaction. Available for 'send' and 'receive' category of transactions.
    "blockindex": n,          (numeric) The block index containing the transaction. Available for 'send' and 'receive' category of transactions.
    "blocktime": xxx,         (numeric) The block time in seconds since epoch (1 Jan 1970 GMT).
    "txid": "transactionid",  (string) The transaction id. Available for 'send' and 'receive' category of transactions.
    "time": xxx,              (numeric) The transaction time in seconds since epoch (Jan 1 1970 GMT).
    "timereceived": xxx,      (numeric) The time received in seconds since epoch (Jan 1 1970 GMT). Available for 'send' and 'receive' category of transactions.
    "comment": "...",       (string) If a comment is associated with the transaction.
    "to": "...",            (string) If a comment to is associated with the transaction.
  ],
  "lastblock": "lastblockhash"     (string) The hash of the last block
}
```

**Examples:**<br/>
These commands take a while to run and the output is very long. These examples have all been pruned heavily.

$ `./commercium-cli listsinceblock`
```
{
  "transactions": [
    {
      "account": "",
      "address": "CQBbbjKg16AXUNKGA7QYMWBnSt3o7Rma7j",
      "category": "generate",
      "amount": 1.80000000,
      "vout": 1,
      "confirmations": 453758,
      "generated": true,
      "blockhash": "0000012e6b647584d5b69e510f8ae8a870b94c9e0672d599ab34decd4c8e286e",
      "blockindex": 0,
      "blocktime": 1580670965,
      "expiryheight": 0,
      "txid": "8f7b1c1ae7686b544db6d5178de720ce5e7cc2341702c00103e8e94bdc390000",
      "walletconflicts": [
      ],
      "time": 1580670965,
      "timereceived": 1580671020,
      "vjoinsplit": [
      ],
      "size": 196
    },
    {
      "account": "",
      "address": "CLLbqBiJ29GE6bq9WHEFBJYjSraRE2t8Rv",
      "category": "generate",
      "amount": 3.60000000,
      "vout": 2,
      "confirmations": 501737,
      "generated": true,
      "blockhash": "0000001a95869ad3d09abf81bb67595da1ba06a67fa50c84fd9087c3545a1597",
      "blockindex": 0,
      "blocktime": 1577654575,
      "expiryheight": 0,
      "txid": "c996e56089a7d52b0887d9123620740b45cfee30633e6a7fe1179787e9d9feff",
      "walletconflicts": [
      ],
      "time": 1577654575,
      "timereceived": 1577654613,
      "vjoinsplit": [
      ],
      "size": 250
    }
  ],
  "lastblock": "0000006a49806e0d466c2985628bea882f5b76741f209c214f3037c7589224e2"
}
```

$ `./commercium-cli listsinceblock "000000000000000bacf66f7497b7dc45ef753ee9a7d38571037cdb1a57f663ad"`
```
{
  "transactions": [
    {
      "account": "",
      "category": "send",
      "amount": -1438.19990000,
      "vout": 0,
      "fee": -0.00010000,
      "confirmations": -1,
      "txid": "7a4357293a8b68bc83ce591243b5592466ec29902082f355539e28727d5cf102",
      "walletconflicts": [
        "8cf641cb58c31f1042db8bcb7bed11bfc6831790a1eb9f136120b00893316b23",
        "6837a1c0ba3ae66d6edae7eaa7892cf1dca5c60a888bab5cd9ca3bda4770b664",
        "316c201967f23fc59311c4ccf58ff3115a2f4af927569cfabc748b64483cef7d",
        "7a3fddb50988f105d1ef77db155c75ab585aaa2d440bd70be39d666a7927f494",
        "d9b278439a1f6e8e052fa4dbee529a35e7f826ce4c64131d39af000786c66fef"
      ],
      "time": 1607413048,
      "timereceived": 1607457412,
      "vjoinsplit": [
        {
          "vpub_old": 1438.19990000,
          "vpub_oldZat": 143819990000,
          "vpub_new": 0.00000000,
          "vpub_newZat": 0,
          "anchor": "917dec609451e3fd1f2f46adf4148f7217dce8cdb7fafc43c82d8aa9cf41d0ca",
          "nullifiers": [
            "f50affe77f2c610c43cccde7aefc616e9748b2282c073519f64c56cc0e8f810f",
            "8f9354f489ee199ba6f4985f0705e87e9bd65839528284d65f7422f6acc568a1"
          ],
          "commitments": [
            "c610530d362cdcdb2c44381c4f74998f9cbac66fa1af970e4d8441b3d70791c2",
            "ea0d870f36ccae4bb4fee230711ea94ad6f3a8a7809a05aff1ce6c1e5308f5fc"
          ],
          "onetimePubKey": "52c2877b7546d85d39c20cfe795c6ee6a0930ef3d9c4912eeb7a6325bfd2fe02",
          "randomSeed": "3151ec1668100c6b6d519f3b4daf66e4e08c2a3e15c670cb3fee3b4bb579c73d",
          "macs": [
            "c507eee51f8ec82218989e5a626d1b44c5f0c063fec40db27748ed93ca895589",
            "87b60e6572c9b6cab0de21b3b15a04a6575cc5e6303d5b61ad0e5be567c1bd0d"
          ],
          "proof": "a0bed742b303498363bb6a1b4cce656c5baabd8d78a4f291ec4dc665d97d858db38f9ed15cc7d8cab9228b82e8fc722aaa8c7f0bddd5e0ce7b064c37215a04af067e7d12c6ace60aedd7d0ee2deaf4e3f72afd2162bb7eab47daf81cbf7f95ef10ecbb3534fae42c58505f8bf4e92eb81b998529c17a3dcd0c2b4cb93a5d043621c63df4508ac373aad5a83d7f6e14cf8d5bb261eedda8248eebfa6cd191b78a717f7df04d2e9ce20909267b31d55dbeb3031c9d01aa53e183ba0b7b764d55b7",
          "ciphertexts": [
            "cf583df2b749201f1d53ea7604e8a54776953358b0d29656ec265e86774726c2af3d83d1935623c33ff4533acda37e10390f61b350e55cf9115d5c79ff3e5eb60d03f2f72d554e0f29538cff775677be7b656af6358c835b87b6891c6ffa94223ee635a469465d70c73d99c975662836e433cd88b7b9f56873c53b9ee2315e60219d5cf880df4b97836633229a584e97906014acd2da73e15e31e98e0f6c2b49ddba5086d653022327067e0720f35017df0a151690221021dde33426e7332586c104a29d17b1f15a84ce4dec649a9d8bf8e7b515b2554cd3931cf1a03e8dd4e4bab9a817a60b00bece4cb67ef353f1a4d5e11a7a62c7a98c8f5c31760b18f926a77e96c55a128b74138b03852df00addfd1e234d847ec92b0bbe75eac21711c3f6398fca4eaa0e80b0f04fd7dd99b1fcf11f8a782d4a1688e8376fa27210db8714dc30ab394a464107fc4b7b368109909895e107572e21e3b110db95c8ab2e6be4747b3733ec54f63749db6372596290832ae9f8e13910e60714104e4541421f4bbe87c9450a2183095c82e7b6fba3adb7ca34b789ec3a222c1d48bef59e52b69feb098c169b68aa816c4844e9c9aad2f65d89977e36b25683e0febac54f68cbe1ceb54dafe7ff8859116072e746805cf811d55b76a57d7a4be9fa520ed1d7e10b36a86bd538e4b483ee3711ecfbd6fe2e9c57a2bd9edd90bb9d155881746dcda1ee7253e7d60168ef1b78b56855a6df11bfcd46275702cbbf69db535f36504f4c92456e226ae675b845ef5fe1043734310891e961870a8e5ff3258f6dadb0ca1cd3d6d65a424c608792cf71b487b223256194f36611179d94",
            "14d5c03852209e299df7b04e4be572b27c33001e7d2ee1c4b0881ddc1bcebada21389cb092b375f90cdbd76031b0fcca55c4ba9d863c5c72884eae29fe471ed549006ef44db15fce4fc7dc8371f4c82794c617df7e1eee0860f728646ba23745348652567fa987fcb41545bbc1a24dbd52759c98a87cb5aee6b5c9756f48f7a7d158763d0393a7a4b6b56b45088f42a7c4bc5ade8ba55f0c358d0f75ba0de28fe866da6501a29a39661a91f39ac675118de686c95f4fa80368ab5dd9ab21f85b1ca526266674bad0ebdaeb4360c0623a63e37cf51e1263b793532863c1c6fbdea7c9447c61dfb5d118d2d16df85f388b873a8847b056f8d0f5980faba331a372cb56d72a00236205ef122a8d7d6e9b437c0c3fdc4d7c1017cfad576c31f36bed2080db74c6d81f8fd4e6dba46bdc0729c3c4a34efc889cadbf7ab26116f2d1d383c099a2b843ca6d53f25167486e87f257c1462760b1f590a019279a92a9a40eb31c14cb5cc473b98e226c10b9229b1f361a805dbc1e7f4a03e3a62e57a674a62eaa85d80a5ff5d8d3c3f4a0e20a23779d687efe28e3ec50bd279f5ed53cef1cf4aa1af1c27fe526e00c2502b42b4c24433d9ee2a8610b0d09ce9bd4eb6a5e4645de377f59da60ed38e907337295a9b8e181e25f0e1e3910822aa6ed7de120d7b7a1c42ac1ea1ad6755e13a614a14f3b0559e60c983d97b619a6b45fe89537990f0654eaa1f90942623e0b27f40a9e531555665cb351cef11605306c096fdd796ce06d986c9d546f55230b56826cf00d9f8b91a16481ebe57dff92106ce0038a607ccd430909d1f7096f6e41cdb681e5cd5feeed07e20224c3"
          ]
        }
      ],
      "size": 119693
    }
  ],
  "lastblock": "0000001ad83f8ad2eefe5b8ab31446b57a7c37d0490da8dc358402473cdda4e3"
}
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listsinceblock", "params": ["000000000000000bacf66f7497b7dc45ef753ee9a7d38571037cdb1a57f663ad", 6] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### listtransactions

**Usage:** listtransactions ( "account" count from includeWatchonly)

**Description:** Returns up to 'count' most recent transactions skipping the first 'from' transactions for account 'account'.

**Arguments:**<br/>
```
1. "account"        (string, optional) DEPRECATED. The account name. Should be "*" or "".
2. count            (numeric, optional, default=10) The number of transactions to return
3. from             (numeric, optional, default=0) The number of transactions to skip
4. includeWatchonly (bool, optional, default=false) Include transactions to watchonly addresses (see 'importaddress')
```

**Result:**<br/>
```
[
  {
    "account":"accountname",       (string) DEPRECATED. The account name associated with the transaction.
                                                It will be "" for the default account.
    "address":"commerciumaddress", (string) The Commercium address of the transaction. Not present for
                                                move transactions (category = move).
    "category":"send|receive|move",(string) The transaction category. 'move' is a local (off blockchain)
                                                transaction between accounts, and not associated with an address,
                                                transaction id or block. 'send' and 'receive' transactions are
                                                associated with an address, transaction id and block details
    "amount": x.xxx,          (numeric) The amount in CMM. This is negative for the 'send' category, and for the
                                         'move' category for moves outbound. It is positive for the 'receive' category,
                                         and for the 'move' category for inbound funds.
    "vout" : n,               (numeric) the vout value
    "fee": x.xxx,             (numeric) The amount of the fee in CMM. This is negative and only available for the
                                         'send' category of transactions.
    "confirmations": n,       (numeric) The number of confirmations for the transaction. Available for 'send' and
                                         'receive' category of transactions.
    "blockhash": "hashvalue", (string) The block hash containing the transaction. Available for 'send' and 'receive'
                                          category of transactions.
    "blockindex": n,          (numeric) The block index containing the transaction. Available for 'send' and 'receive'
                                          category of transactions.
    "txid": "transactionid", (string) The transaction id. Available for 'send' and 'receive' category of transactions.
    "time": xxx,              (numeric) The transaction time in seconds since epoch (midnight Jan 1 1970 GMT).
    "timereceived": xxx,      (numeric) The time received in seconds since epoch (midnight Jan 1 1970 GMT). Available
                                          for 'send' and 'receive' category of transactions.
    "comment": "...",       (string) If a comment is associated with the transaction.
    "otheraccount": "accountname",  (string) For the 'move' category of transactions, the account the funds came
                                          from (for receiving funds, positive amounts), or went to (for sending funds,
                                          negative amounts).
    "size": n,                (numeric) Transaction size in bytes
  }
]
```

**Examples:**<br/>
List the most recent 10 transactions in the system<br/>
`> commercium-cli listtransactions`
```
[
  {
    "account": "",
    "address": "CagACW6teJ1igEHyN4T3aAKdPxE7iR3iii",
    "category": "immature",
    "amount": 1.80000000,
    "vout": 1,
    "confirmations": 24,
    "generated": true,
    "blockhash": "00000005b900af51f083feb79f566b9ae2d78e7ae8d611c28706d6c2c589b5ea",
    "blockindex": 0,
    "blocktime": 1608326543,
    "expiryheight": 0,
    "txid": "9fbf9f6410b341a4cecf2c4a530ff7b0e79b4c962511aa27a89cfd6b1834e03d",
    "walletconflicts": [
    ],
    "time": 1608326543,
    "timereceived": 1608326554,
    "vjoinsplit": [
    ],
    "size": 197
  },
  ...
]
```

List transactions 100 to 101<br/>
`> commercium-cli listtransactions "*" 2 100`
```
[
  {
    "account": "",
    "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
    "category": "generate",
    "amount": 1.80000000,
    "vout": 1,
    "confirmations": 240,
    "generated": true,
    "blockhash": "00000028639d430dbfdbaf6290634338d87ec582d25a61c83b5d42fde95ac48f",
    "blockindex": 0,
    "blocktime": 1608312994,
    "expiryheight": 0,
    "txid": "4c858d4b616b930e72e349d3ec6b4885e146580f944dd9c818954db9f7bd1dc1",
    "walletconflicts": [
    ],
    "time": 1608312994,
    "timereceived": 1608313020,
    "vjoinsplit": [
    ],
    "size": 197
  },
  {
    "account": "",
    "address": "CQ88NBxV3ipfVAPKpKe2REY1CoHPug9TeT",
    "category": "generate",
    "amount": 1.80000000,
    "vout": 1,
    "confirmations": 237,
    "generated": true,
    "blockhash": "00000069e905eb2043b4925f98a38c35d2f43add6e0bc57cd4bfe5aa278b46c3",
    "blockindex": 0,
    "blocktime": 1608313179,
    "expiryheight": 0,
    "txid": "dd0aa48a6833d77e2115bcac7e996b82eba08b2b20f06c8fa0999c512d0c4602",
    "walletconflicts": [
    ],
    "time": 1608313179,
    "timereceived": 1608313192,
    "vjoinsplit": [
    ],
    "size": 197
  }
]
```
List transactions 100 to 120 as a json rpc call<br/>
`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listtransactions", "params": ["*", 20, 100] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": [
    {
      "account": "",
      "address": "CQPQH4xfpX24WPE77pzrrCL1EZJtndNTj5",
      "category": "generate",
      "amount": 1.8,
      "vout": 0,
      "confirmations": 269,
      "generated": true,
      "blockhash": "000000ebfde54328a2326b6c942d239622fdd382e9cb217f70470be3bed82778",
      "blockindex": 0,
      "blocktime": 1610735842,
      "expiryheight": 0,
      "txid": "df2c01164b96cc30d308b1fb0649f62aaf74f7fc7370345046cb5e7006a4c73e",
      "walletconflicts": [],
      "time": 1610735842,
      "timereceived": 1610735866,
      "vjoinsplit": [],
      "size": 197
    },
    ...
  ],
  "error": null,
  "id": "curltest"
}
```
<hr>

### listunspent

**Usage:** listunspent ( minconf maxconf  ["address",...] )

**Description:** Returns array of unspent transaction outputs
with between minconf and maxconf (inclusive) confirmations.
Optionally filter to only include txouts paid to specified addresses.
Results are an array of Objects, each of which has:
{txid, vout, scriptPubKey, amount, confirmations}

**Arguments:**<br/>
```
1. minconf          (numeric, optional, default=1) The minimum confirmations to filter
2. maxconf          (numeric, optional, default=9999999) The maximum confirmations to filter
3. "addresses"    (string) A json array of Commercium addresses to filter
    [
      "address"   (string) Commercium address
      ,...
    ]
```

**Result:**<br/>
```
[                   (array of json object)
  {
    "txid" : "txid",          (string) the transaction id
    "vout" : n,               (numeric) the vout value
    "generated" : true|false  (boolean) true if txout is a coinbase transaction output
    "address" : "address",  (string) the commercium address
    "account" : "account",  (string) DEPRECATED. The associated account, or "" for the default account
    "scriptPubKey" : "key", (string) the script key
    "amount" : x.xxx,         (numeric) the transaction amount in CMM
    "confirmations" : n,      (numeric) The number of confirmations
    "redeemScript" : n        (string) The redeemScript if scriptPubKey is P2SH
    "spendable" : xxx         (bool) Whether we have the private keys to spend this output
  }
  ,...
]
```

**Examples:**<br/>
These produce a lot of output, so the examples are heavily prunned.<br/>
$ `./commercium-cli listunspent`
```
[
  {
    "txid": "cd0dc7a93cf366affe5e8e274b37744c9f7c8ef56beb01cebbbd02f77747a700",
    "vout": 1,
    "generated": true,
    "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
    "account": "",
    "scriptPubKey": "76a914064feec236a6897e6519a1a04aa3700a033d11ef88ac",
    "amount": 1.80000000,
    "confirmations": 399,
    "spendable": true
  },
  {
    "txid": "0c99b99deb7f72fdf5e1819993401eb1a31a4fe6c682c536be7f8fcab781ea00",
    "vout": 1,
    "generated": true,
    "address": "CYMFPvmhcLYNvvvNxEMPVNrmqTTATocvKp",
    "account": "",
    "scriptPubKey": "76a914ae407c3414ff79f9fc01f8614269af46badac78d88ac",
    "amount": 1.80000000,
    "confirmations": 565,
    "spendable": true
  },
  ...
]
```

$ `./commercium-cli listunspent 6 9999999 "[\"CYMFPvmhcLYNvvvNxEMPVNrmqTTATocvKp\",\"CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F\"]"`
```
[
  {
    "txid": "cd0dc7a93cf366affe5e8e274b37744c9f7c8ef56beb01cebbbd02f77747a700",
    "vout": 1,
    "generated": true,
    "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
    "account": "",
    "scriptPubKey": "76a914064feec236a6897e6519a1a04aa3700a033d11ef88ac",
    "amount": 1.80000000,
    "confirmations": 400,
    "spendable": true
  },
  ...
  {
    "txid": "244ea6209284ae6ae65d3e69e02ee695d2efe614e62b56fa468fe23ec07689ff",
    "vout": 1,
    "generated": true,
    "address": "CH3GP1YZzWja38oMhPA2RRDa2fGxT1U49F",
    "account": "",
    "scriptPubKey": "76a914064feec236a6897e6519a1a04aa3700a033d11ef88ac",
    "amount": 1.80000000,
    "confirmations": 324,
    "spendable": true
  }
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "listunspent", "params": [6, 9999999 "[\"t1PGFqEzfmQch1gKD3ra4k18PNj3tTUUSqg\",\"t1LtvqCaApEdUGFkpKMM4MstjcaL4dKg8SP\"]"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### lockunspent

**Usage:** lockunspent unlock [{"txid":"txid","vout":n},...]

**Description:** Updates list of temporarily unspendable outputs.
Temporarily lock (unlock=false) or unlock (unlock=true) specified transaction outputs.
A locked transaction output will not be chosen by automatic coin selection, when spending Commercium.
Locks are stored in memory only. Nodes start with zero locked outputs, and the locked output list
is always cleared (by virtue of process exit) when a node stops or fails.
Also see the [listunspent](#listunspent) call

**Arguments:**<br/>
```
1. unlock            (boolean, required) Whether to unlock (true) or lock (false) the specified transactions
2. "transactions"    (string, required) A json array of objects. Each object the txid (string) vout (numeric)
     [           (json array of json objects)
       {
         "txid":"id",    (string) The transaction id
         "vout": n         (numeric) The output number
       }
       ,...
     ]
```

**Result:**<br/>
true|false    (boolean) Whether the command was successful or not

**Examples:**<br/>
List the unspent transactions<br/>
`> commercium-cli listunspent`

Lock an unspent transaction<br/>
`> commercium-cli lockunspent false "[{\"txid\":\"a08e6907dbbd3d809776dbfc5d82e371b764ed838b5655e72f463568df1aadf0\",\"vout\":1}]"`

List the locked transactions<br/>
`> commercium-cli listlockunspent`

Unlock the transaction again<br/>
`> commercium-cli lockunspent true "[{\"txid\":\"a08e6907dbbd3d809776dbfc5d82e371b764ed838b5655e72f463568df1aadf0\",\"vout\":1}]"`

As a json rpc call<br/>
`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "lockunspent", "params": [false, "[{\"txid\":\"a08e6907dbbd3d809776dbfc5d82e371b764ed838b5655e72f463568df1aadf0\",\"vout\":1}]"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### move

**Usage:** move "fromaccount" "toaccount" amount ( minconf "comment" )

**Description:** DEPRECATED. Move a specified amount from one account in your wallet to another.

Accounts are not supported so this command will always return an error.

**Arguments:**<br/>
```
1. "fromaccount"     (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
2. "toaccount"       (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
3. amount            (numeric) Quantity of CMM to move between accounts.
4. minconf           (numeric, optional, default=1) Only use funds with at least this many confirmations.
5. "comment"         (string, optional) An optional comment, stored in the wallet only.
```

**Result:**<br/>
true|false           (boolean) true if successful.

**Examples:**<br/>

Move 0.01 CMM from the default account to the account named tabby<br/>
$ `./commercium-cli move "" "tabby" 0.01`
```
error code: -11
error message:
Accounts are unsupported
```

Move 0.01 CMM timotei to akiko with a comment and funds have 6 confirmations<br/>
$ `./commercium-cli move "timotei" "akiko" 0.01 6 "happy birthday!"`
```
error code: -11
error message:
Accounts are unsupported
```

As a json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "move", "params": ["timotei", "akiko", 0.01, 6, "happy birthday!"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### sendfrom

**Usage:** sendfrom "fromaccount" "tocommerciumaddress" amount ( minconf "comment" "comment-to" )

**Description:** DEPRECATED (use sendtoaddress). Sent an amount from an account to a Commercium address. The amount is a real and is rounded to the nearest 0.00000001.

**Arguments:**<br/>
```
1. "fromaccount"          (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
2. "tocommerciumaddress"  (string, required) The commercium address to send funds to.
3. amount                 (numeric, required) The amount in CMM (transaction fee is added on top).
4. minconf                (numeric, optional, default=1) Only use funds with at least this many confirmations.
5. "comment"              (string, optional) A comment used to store what the transaction is for.
                                     This is not part of the transaction, just kept in your wallet.
6. "comment-to"           (string, optional) An optional comment to store the name of the person or organization
                                     to which you're sending the transaction. This is not part of the transaction,
                                     it is just kept in your wallet.
```

**Result:**<br/>
"transactionid"        (string) The transaction id.

**Examples:**<br/>
Send 0.01 CMM from the default account to the address, must have at least 1 confirmation<br/>
$ `./commercium-cli sendfrom "" "CPmvbgTS4udzXB3nuyVA7Q8TV3Wfo9VQGb" 0.01`
```
6ca198793d679eea22b2cec7efb113cb2fb6f4b5bfb6def5801159496855394b
```
Here we can see what it did:<br/>
$ `./commercium-cli gettransaction 6ca198793d679eea22b2cec7efb113cb2fb6f4b5bfb6def5801159496855394b`
```
{
  "amount": 0.00000000,
  "fee": -0.00000245,
  "confirmations": 3,
  "blockhash": "0000007fec9e95b5a7fb8a6ba9717a50b3819740546e20ca6e2c1a758ab59d4e",
  "blockindex": 1,
  "blocktime": 1608332581,
  "expiryheight": 1002297,
  "txid": "6ca198793d679eea22b2cec7efb113cb2fb6f4b5bfb6def5801159496855394b",
  "walletconflicts": [
  ],
  "time": 1608332534,
  "timereceived": 1608332534,
  "vjoinsplit": [
  ],
  "details": [
    {
      "account": "",
      "address": "CPmvbgTS4udzXB3nuyVA7Q8TV3Wfo9VQGb",
      "category": "send",
      "amount": -0.01000000,
      "vout": 0,
      "fee": -0.00000245,
      "size": 244
    },
    {
      "account": "",
      "address": "CPmvbgTS4udzXB3nuyVA7Q8TV3Wfo9VQGb",
      "category": "receive",
      "amount": 0.01000000,
      "vout": 0,
      "size": 244
    }
  ],
  "hex": "0400008085202f8901eac454cd3b34498f88e986e3034b0d4605755d5af1a9413d1fdb16a175a8e4bf000000006a473044022062050a772d8ed4c6b794ef4617237ba706a9966a214c57b060229f30fde37d260220634787a6c9115b87b4a4b507f16aef5609eebf77161f91b32219191c0892aa96012102dbd6c6a3bd2f69252e21960f2ec87a6007c932027174307c9916083d5798cabafeffffff0240420f00000000001976a91450320f982903af8e1e42d95a08bd9f48b434833688ac6b2c5202000000001976a9141b481edcfa5b2bd4a45db973bbdff55b00fb14c088ac1a4b0f00394b0f000000000000000000000000"
}
````

Send 0.01 from the tabby account to the given address, funds must have at least 6 confirmations<br/>
$ `./commercium-cli sendfrom "tabby" "t1M72Sfpbz1BPpXFHz9m3CdqATR44Jvaydd" 0.01 6 "donation" "seans outpost"`
```
error code: -11
error message:
Accounts are unsupported
```

As a json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "sendfrom", "params": ["tabby", "t1M72Sfpbz1BPpXFHz9m3CdqATR44Jvaydd", 0.01, 6, "donation", "seans outpost"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### sendmany

**Usage:** sendmany "fromaccount" {"address":amount,...} ( minconf "comment" ["address",...] )

**Description:** Send multiple times. Amounts are decimal numbers with at most 8 digits of precision.

**Arguments:**<br/>
```
1. "fromaccount"           (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
2. "amounts"               (string, required) A json object with addresses and amounts
    {
      "address":amount     (numeric) The commercium address is the key, the numeric amount in CMM is the value
      ,...
    }
3. minconf                 (numeric, optional, default=1) Only use the balance confirmed at least this many times.
4. "comment"               (string, optional) A comment
5. subtractfeefromamount   (string, optional) A json array with addresses.
                           The fee will be equally deducted from the amount of each selected address.
                           Those recipients will receive less Commercium than you enter in their corresponding amount field.
                           If no addresses are specified here, the sender pays the fee.
    [
      "address"            (string) Subtract fee from this address
      ,...
    ]
```

**Result:**<br/>
"transactionid"            (string) The transaction id for the send. Only 1 transaction is created regardless of the number of addresses.

**Examples:**<br/>
Send two amounts to two different addresses:<br/>
`> commercium-cli sendmany "" "{\"Cc2F8jNv5AKkJaGBfUv4f6hYZaJ96YXvGD\":0.01,\"CP4vgFvpdfXL27t3jn7AJRHRTUkT6pGAhj\":0.02}"`
```
8a6f53645f6a8177b5ee492e8ddfcc36b00c1c03d1dcb46162d74815cb0e18e4
```
Let's see what happened:<br/>
`> commercium-cli gettransaction 8a6f53645f6a8177b5ee492e8ddfcc36b00c1c03d1dcb46162d74815cb0e18e4`
```
{
  "amount": 0.00000000,
  "fee": -0.00000278,
  "confirmations": 0,
  "txid": "8a6f53645f6a8177b5ee492e8ddfcc36b00c1c03d1dcb46162d74815cb0e18e4",
  "walletconflicts": [
  ],
  "time": 1608333112,
  "timereceived": 1608333112,
  "vjoinsplit": [
  ],
  "details": [
    {
      "account": "",
      "address": "CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa",
      "category": "send",
      "amount": -0.01000000,
      "vout": 0,
      "fee": -0.00000278,
      "size": 278
    },
    {
      "account": "",
      "address": "CRHTUkT6pGAhjP4vg2RFvpdfXL7t3jn7AJ",
      "category": "send",
      "amount": -0.02000000,
      "vout": 2,
      "fee": -0.00000278,
      "size": 278
    },
    {
      "account": "",
      "address": "CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa",
      "category": "receive",
      "amount": 0.01000000,
      "vout": 0,
      "size": 278
    },
    {
      "account": "",
      "address": "CRHTUkT6pGAhjP4vg2RFvpdfXL7t3jn7AJ",
      "category": "receive",
      "amount": 0.02000000,
      "vout": 2,
      "size": 278
    }
  ],
  "hex": "0400008085202f89014b39556849591180f5deb6bfb5f4b62fcb13b1efc7ceb222ea9e673d7998a16c010000006a47304402201338feb47b7713674e45400e93e902622748e3d648975abd77528b892b948646022072ada0a35cd19175044973c2a18f2737199b46b8a32ce26e9f8a6e6717d70e5b0121022e645724b8043c2f136f606f62b94e2f400672534a64b9bf8369d9c5f4cea944feffffff0340420f00000000001976a914adf7c8c551667a18d514c85f811b6c836fb89d6c88ac95642402000000001976a9146a5dc2bd613f213594ddfe29be5250a484157e6888ac80841e00000000001976a91460c006ff43a25e995bd099f51875f93e4d7bfd2888ac1f4b0f003e4b0f000000000000000000000000"
}
```
It actually did something. Interesting.
```
            CPmvbgTS4udzXB3nuyVA7Q8TV3Wfo9VQGb      10893.91572376
            CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa          0.01000000
            CSAJWyyMmnDSLW31eL3V2sj89R1vqtgZm5          0.35939477
            CRHTUkT6pGAhjP4vg2RFvpdfXL7t3jn7AJ          0.02000000
```

Send two amounts to two different addresses setting the confirmation and comment:<br/>
`> commercium-cli sendmany "" "{\"CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa\":0.01,\"CRHTUkT6pGAhjP4vg2RFvpdfXL7t3jn7AJ\":0.02}" 6 "testing"`

Send two amounts to two different addresses, subtract fee from amount:<br/>
`> commercium-cli sendmany "" "{\"CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa\":0.01,\"CRHTUkT6pGAhjP4vg2RFvpdfXL7t3jn7AJ\":0.02}" 1 "" "[\"CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa\",\"CRHTUkT6pGAhjP4vg2RFvpdfXL7t3jn7AJ\"]"`

As a json rpc call<br/>
`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "sendmany", "params": ["", "{\"CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa\":0.01,\"CRHTUkT6pGAhjP4vg2RFvpdfXL7t3jn7AJ\":0.02}", 6, "testing"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### sendtoaddress

**Usage:** sendtoaddress "commerciumaddress" amount ( "comment" "comment-to" subtractfeefromamount )

**Description:** Send an amount to a given address. The amount is a real and is rounded to the nearest 0.00000001

**Arguments:**<br/>
```
1. "commerciumaddress"  (string, required) The commercium address to send to.
2. "amount"             (numeric, required) The amount in CMM to send. eg 0.1
3. "comment"            (string, optional) A comment used to store what the transaction is for.
                             This is not part of the transaction, just kept in your wallet.
4. "comment-to"         (string, optional) A comment to store the name of the person or organization
                             to which you're sending the transaction. This is not part of the
                             transaction, just kept in your wallet.
5. subtractfeefromamount (boolean, optional, default=false) The fee will be deducted from the amount being sent. The recipient will receive the amount you entered minus the transaction fee.
```

**Result:**<br/>
"transactionid"  (string) The transaction id.

**Examples:**<br/>
`> commercium-cli sendtoaddress "CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa" 0.1`

`> commercium-cli sendtoaddress "CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa" 0.1 "donation" "seans outpost"`

`> commercium-cli sendtoaddress "CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa" 0.1 "" "" true`

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "sendtoaddress", "params": ["CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa", 0.1, "donation", "seans outpost"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### setaccount

**Usage:** setaccount "commerciumaddress" ""

**Description:** DEPRECATED. Sets the account associated with the given address.<br/>
NOTE: Can only set the Commercium address to the default account which is not useful.

**Arguments:**<br/>
```
1. "commerciumaddress"  (string, required) The Commercium address to be associated with an account.
2. ""                   (string, required) MUST be set to the empty string "" to represent the default account. Passing any other string will result in an error.
```

**Examples:**<br/>
When using a valid Commercium address:<br/>
`> commercium-cli setaccount "CLpzRMSUgwpuqJeg3b16ca6h31HLtx83Au" ""`

`> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "setaccount", "params": ["CLpzRMSUgwpuqJeg3b16ca6h31HLtx83Au", ""] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`
```
{
  "result": null,
  "error": null,
  "id": "curltest"
}
```
<hr>

### settxfee

**Usage:** settxfee amount

**Description:** Set the transaction fee per kB.

**Arguments:**<br/>
```
1. amount         (numeric, required) The transaction fee in CMM/kB rounded to the nearest 0.00000001
```

**Result:**<br/>
true|false        (boolean) Returns true if successful

**Examples:**<br/>
$ `./commercium-cli settxfee 0.00001`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "settxfee", "params": [0.00001] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### signmessage

**Usage:** signmessage "commerciumaddress" "message"

**Description:** Sign a message with the private key of an address

**Arguments:**<br/>
```
1. "commerciumaddress"  (string, required) The Commercium address to use for the private key.
2. "message"         (string, required) The message to create a signature of.
```

**Result:**<br/>
"signature"          (string) The signature of the message encoded in base 64

**Examples:**<br/>
Unlock the wallet for 30 seconds<br/>
$ `./commercium-cli walletpassphrase "mypassphrase" 30`

Create the signature<br/>
$ `./commercium-cli signmessage "t14oHp2v54vfmdgQ3v3SNuQga8JKHTNi2a1" "my message"`

Verify the signature<br/>
$ `./commercium-cli verifymessage "t14oHp2v54vfmdgQ3v3SNuQga8JKHTNi2a1" "signature" "my message"`

As json rpc<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "signmessage", "params": ["t14oHp2v54vfmdgQ3v3SNuQga8JKHTNi2a1", "my message"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_exportkey

**Usage:** z_exportkey "zaddr"

**Description:** Reveals the zkey corresponding to 'zaddr'.
Then the z_importkey can be used with this output

**Arguments:**<br/>
```
1. "zaddr"   (string, required) The zaddr for the private key
```

**Result:**<br/>
"key"                  (string) The private key

**Examples:**<br/>
$ `./commercium-cli z_exportkey "myaddress"`

$ `./commercium-cli z_importkey "mykey"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_exportkey", "params": ["myaddress"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_exportviewingkey

**Usage:** z_exportviewingkey "zaddr"

**Description:** Reveals the viewing key corresponding to 'zaddr'.
Then the z_importviewingkey can be used with this output

**Arguments:**<br/>
```
1. "zaddr"   (string, required) The zaddr for the viewing key
```

**Result:**<br/>
"vkey"                  (string) The viewing key

**Examples:**<br/>
$ `./commercium-cli z_exportviewingkey "myaddress"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_exportviewingkey", "params": ["myaddress"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_exportwallet

**Usage:** z_exportwallet "filename"

**Description:** Exports all wallet keys, for caddr and zaddr, in a human-readable format.  Overwriting an existing file is not permitted.

**Arguments:**<br/>
```
1. "filename"    (string, required) The filename, saved in folder set by commerciumd -exportdir option
```

**Result:**<br/>
"path"           (string) The full path of the destination file

**Examples:**<br/>

$ `./commercium-cli z_exportwallet "test"`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_exportwallet", "params": ["test"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_getbalance

**Usage:** z_getbalance "address" ( minconf )

**Description:** Returns the balance of a caddr or zaddr belonging to the node's wallet.

CAUTION: If the wallet has only an incoming viewing key for this address, then spends cannot be
detected, and so the returned balance may be larger than the actual balance.

**Arguments:**<br/>
```
1. "address" (string) The selected address. It may be a transparent or private address.
2. minconf (numeric, optional, default=1) Only include transactions confirmed at least this many times.
```

**Result:**<br/>
amount (numeric) The total amount in CMM received for this address.

**Examples:**<br/>

The total amount received by address "myaddress"

$ `./commercium-cli z_getbalance "myaddress"`<br/>

$ `./commercium-cli z_getbalance zs15l49dzdj50e4r8h93ykxzxjxygylsp8788pxf56u440yfc3d38e7qt4gfuau6xdv87myye5ek7s$ `
```
0.00000000
```

The total amount received by address "myaddress" at least 5 blocks confirmed

$ `./commercium-cli z_getbalance "myaddress" 5`

<hr>

### z_getnewaddress

**Usage:** z_getnewaddress ( type )

**Description:** Returns a new shielded address for receiving payments.

With no arguments, returns a Sapling address.

**Arguments:**<br/>
```
1. "type" (string, optional, default="sapling") The type of address. One of ["sprout", "sapling"].
```

**Result:**<br/>
"zcashaddress" (string) The new shielded address.

**Examples:**<br/>

$ `./commercium-cli z_getnewaddress`
```
zs158h8ge55xa5m0d20hx0amzc0w8d08e9l2j9prcrncdk9mkk0f56kakkxx4laxu7eezfdwlaf7sr
```
$ `./commercium-cli z_getnewaddress sapling`
```
zs1njt28p0kt26fl3qhnkwgtmz3v9ay08dlpqhzd5qhp3lqwznjmwe6kq2qled36szv4scw24q0uzu
```

<hr>

### z_getoperationresult

**Usage:** z_getoperationresult (["operationid", ... ])

**Description:** Retrieve the result and status of an operation which has finished, and then remove the operation from memory.

HINT: Use the command `./commercium-cli z_listoperationids` to get a list of "operationid".

**Arguments:**<br/>
```
1. "operationid"         (array, optional) A list of operation ids we are interested in.  If not provided, examine all operations known to the node.
```

**Result:**<br/>
"    [object, ...]"      (array) A list of JSON objects

**Examples:**<br/>

$ `./commercium-cli z_getoperationresult '["operationid", ... ]'`

$ `./commercium-cli z_getoperationresult '["opid-674f497c-c117-4d48-aa48-3e813ce140f4"]'`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_getoperationresult", "params": ['["operationid", ... ]'] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_getoperationstatus

**Usage:** z_getoperationstatus (["operationid", ... ])

**Description:** Get operation status and any associated result or error data. The operation will remain in memory.

**Arguments:**<br/>
```
1. "operationid" (array, optional) A list of operation ids we are interested in. If not provided, examine all operations known to the node.
```

**Result:**<br/>
" [object, ...]" (array) A list of JSON objects

**Examples:**<br/>
$ `./commercium-cli z_getoperationstatus '["opid-e21030af-048b-48b7-8408-6ee5417e280d"]'`

<hr>

### z_gettotalbalance

**Usage:** z_gettotalbalance ( minconf includeWatchonly )

**Description:** Return the total value of funds stored in the node's wallet.

CAUTION: If the wallet contains any addresses for which it only has incoming viewing keys,
the returned private balance may be larger than the actual balance, because spends cannot
be detected with incoming viewing keys.

**Arguments:**<br/>
```
1. minconf          (numeric, optional, default=1) Only include private and transparent transactions confirmed at least this many times.
2. includeWatchonly (bool, optional, default=false) Also include balance in watchonly addresses (see 'importaddress' and 'z_importviewingkey')
```

**Result:**<br/>
```
{
  "transparent": xxxxx,     (numeric) the total balance of transparent funds
  "private": xxxxx,         (numeric) the total balance of private funds (in both Sprout and Sapling addresses)
  "total": xxxxx,           (numeric) the total balance of both transparent and private funds
}
```

**Examples:**<br/>
The total amount in the wallet<br/>
$ `./commercium-cli z_gettotalbalance`

The total amount in the wallet at least 5 blocks confirmed<br/>
$ `./commercium-cli z_gettotalbalance 5`

As a json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_gettotalbalance", "params": [5] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_importkey

**Usage:** z_importkey "zkey" ( rescan startHeight )

**Description:** Adds a zkey (as returned by z_exportkey) to your wallet.

**Arguments:**<br/>
```
1. "zkey"             (string, required) The zkey (see z_exportkey)
2. rescan             (string, optional, default="whenkeyisnew") Rescan the wallet for transactions - can be "yes", "no" or "whenkeyisnew"
3. startHeight        (numeric, optional, default=0) Block height to start rescan from
```

Note: This call can take minutes to complete if rescan is true.

**Result:**<br/>

**Examples:**<br/>
Export a zkey<br/>
$ `./commercium-cli z_exportkey "myaddress"`

Import the zkey with rescan<br/>
$ `./commercium-cli z_importkey "mykey"`

Import the zkey with partial rescan<br/>
$ `./commercium-cli z_importkey "mykey" whenkeyisnew 30000`

Re-import the zkey with longer partial rescan<br/>
$ `./commercium-cli z_importkey "mykey" yes 20000`

As a JSON-RPC call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_importkey", "params": ["mykey", "no"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_importviewingkey

**Usage:** z_importviewingkey "vkey" ( rescan startHeight )

**Description:** Adds a viewing key (as returned by z_exportviewingkey) to your wallet.

**Arguments:**<br/>
```
1. "vkey"             (string, required) The viewing key (see z_exportviewingkey)
2. rescan             (string, optional, default="whenkeyisnew") Rescan the wallet for transactions - can be "yes", "no" or "whenkeyisnew"
3. startHeight        (numeric, optional, default=0) Block height to start rescan from
```

Note: This call can take minutes to complete if rescan is true.

**Result:**<br/>

**Examples:**<br/>
Import a viewing key<br/>
$ `./commercium-cli z_importviewingkey "vkey"`

Import the viewing key without rescan<br/>
$ `./commercium-cli z_importviewingkey "vkey", no`

Import the viewing key with partial rescan<br/>
$ `./commercium-cli z_importviewingkey "vkey" whenkeyisnew 30000`

Re-import the viewing key with longer partial rescan<br/>
$ `./commercium-cli z_importviewingkey "vkey" yes 20000`

As a JSON-RPC call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_importviewingkey", "params": ["vkey", "no"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_importwallet

**Usage:** z_importwallet "filename"

**Description:** Imports caddr and zaddr keys from a wallet export file (see z_exportwallet).

**Arguments:**<br/>
```
1. "filename"    (string, required) The wallet file
```

**Result:**<br/>

**Examples:**<br/>

Dump the wallet<br/>
$ `./commercium-cli z_exportwallet "nameofbackup"`

Import the wallet<br/>
$ `./commercium-cli z_importwallet "path/to/exportdir/nameofbackup"`

Import using the json rpc call<br/>
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_importwallet", "params": ["path/to/exportdir/nameofbackup"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

## z_listaddresses

**Usage:** z_listaddresses ( includeWatchonly )

**Description:** Returns the list of Sprout and Sapling shielded addresses belonging to the wallet.

**Arguments:**<br/>
```
1. includeWatchonly (bool, optional, default=false) Also include watchonly addresses (see 'z_importviewingkey')
```

**Result:**<br/>
    [ (json array of string) "zaddr" (string) a zaddr belonging to the wallet ,... ]

**Examples:**<br/>
$ `./commercium-cli z_listaddresses`
```
[
  "zs1a56gfj8n7uax7pqvu4n3yf2h96y2dm0tty3sx6dncu50fnjzydm5adnkyylfke0hs85ejg4w6sw"
]
```

<hr>

### z_listoperationids

**Usage:** z_listoperationids

**Description:** Returns the list of operation ids currently known to the wallet.

**Arguments:**<br/>
```
1. "status"         (string, optional) Filter result by the operation's state e.g. "success".
```

**Result:**<br/>
```
[                     (json array of string)
  "operationid"       (string) an operation id belonging to the wallet
  ,...
]
```

**Examples:**<br/>
$ `./commercium-cli z_listoperationids`
```
[
]
```
$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_listoperationids", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_listreceivedbyaddress

**Usage:** z_listreceivedbyaddress "address" ( minconf )

**Description:** Return a list of amounts received by a zaddr belonging to the node's wallet.

**Arguments:**<br/>
```
1. "address"        (string) The private address.
2. minconf          (numeric, optional, default=1) Only include transactions confirmed at least this many times.
```

**Result:**<br/>
```
{
  "txid": "txid",           (string) the transaction id
  "amount": xxxxx,         (numeric) the amount of value in the note
  "memo": xxxxx,           (string) hexadecimal string representation of memo field
  "jsindex" (sprout) : n,     (numeric) the joinsplit index
  "jsoutindex" (sprout) : n,     (numeric) the output index of the joinsplit
  "outindex" (sapling) : n,     (numeric) the output index
  "change": true|false,    (boolean) true if the address that received the note is also one of the sending addresses
}
```
If zaddr is invalid returns:
```
error code: -5
error message:
Invalid zaddr.
```

**Examples:**<br/>
$ `./commercium-cli z_listreceivedbyaddress "zs1a56gfj8n7uax7pqvu4n3yf2h96y2dm0tty3sx6dncu50fnjzydm5adnkyylfke0hs85ejg4w6sw"`
```
[
  {
    "txid": "c808c66d23a11e9a5df25b0ea287db629b79086e236330a0e3055bd6470c01ff",
    "amount": 5400.00000000,
    "memo": "f600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "jsindex": 0,
    "jsoutindex": 1,
    "change": false
  }
]
```

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_listreceivedbyaddress", "params": ["zs1a56gfj8n7uax7pqvu4n3yf2h96y2dm0tty3sx6dncu50fnjzydm5adnkyylfke0hs85ejg4w6sw"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_listunspent

**Usage:** z_listunspent ( minconf maxconf includeWatchonly ["zaddr",...] )

**Description:** Returns array of unspent shielded notes with between minconf and maxconf (inclusive) confirmations.

Optionally filter to only include notes sent to specified addresses.
When minconf is 0, unspent notes with zero confirmations are returned, even though they are not immediately spendable.

Results are an array of Objects, each of which has:<br/>
{txid, jsindex, jsoutindex, confirmations, address, amount, memo} (Sprout)<br/>
{txid, outindex, confirmations, address, amount, memo} (Sapling)<br/>

**Arguments:**<br/>
```
1. minconf          (numeric, optional, default=1) The minimum confirmations to filter
2. maxconf          (numeric, optional, default=9999999) The maximum confirmations to filter
3. includeWatchonly (bool, optional, default=false) Also include watchonly addresses (see 'z_importviewingkey')
4. "addresses"      (string) A json array of zaddrs (both Sprout and Sapling) to filter on.  Duplicate addresses not allowed.
    [
      "address"     (string) zaddr
      ,...
    ]
```

**Result:**<br/>
```
[                             (array of json object)
  {
    "txid" : "txid",          (string) the transaction id
    "jsindex" (sprout) : n,       (numeric) the joinsplit index
    "jsoutindex" (sprout) : n,       (numeric) the output index of the joinsplit
    "outindex" (sapling) : n,       (numeric) the output index
    "confirmations" : n,       (numeric) the number of confirmations
    "spendable" : true|false,  (boolean) true if note can be spent by wallet, false if address is watchonly
    "address" : "address",    (string) the shielded address
    "amount": xxxxx,          (numeric) the amount of value in the note
    "memo": xxxxx,            (string) hexademical string representation of memo field
    "change": true|false,     (boolean) true if the address that received the note is also one of the sending addresses
  }
  ,...
]
```

**Examples:**<br/>
TODO: some output would be nice.
$ `./commercium-cli z_listunspent`

$ `./commercium-cli z_listunspent 6 9999999 false "[\"zs1a56gfj8n7uax7pqvu4n3yf2h96y2dm0tty3sx6dncu50fnjzydm5adnkyylfke0hs85ejg4w6sw\",\"zs15l49dzdj50e4r8h93ykxzxjxygylsp8788pxf56u440yfc3d38e7qt4gfuau6xdv87myye5ek7s\"]"`


$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_listunspent", "params": [6 9999999 false "[\"zs1a56gfj8n7uax7pqvu4n3yf2h96y2dm0tty3sx6dncu50fnjzydm5adnkyylfke0hs85ejg4w6sw\",\"zs15l49dzdj50e4r8h93ykxzxjxygylsp8788pxf56u440yfc3d38e7qt4gfuau6xdv87myye5ek7s\"]"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`

<hr>

### z_mergetoaddress

**Usage:** z_mergetoaddress ["fromaddress", ... ] "toaddress" ( fee ) ( transparent_limit ) ( shielded_limit ) ( memo )

**Description:** Merge multiple UTXOs and notes into a single UTXO or note.  Coinbase UTXOs are ignored; use `z_shieldcoinbase` to combine those into a single note.

WARNING: z_mergetoaddress is disabled.<br/>
To enable it, restart zcashd with the -experimentalfeatures and
-zmergetoaddress commandline options, or add these two lines
to the commercium.conf file:

experimentalfeatures=1<br/>
zmergetoaddress=1<br/>

This is an asynchronous operation, and UTXOs selected for merging will be locked.  If there is an error, they are unlocked.  The RPC call `listlockunspent` can be used to return a list of locked UTXOs.

The number of UTXOs and notes selected for merging can be limited by the caller.  If the transparent limit
parameter is set to zero, and Overwinter is not yet active, the -mempooltxinputlimit option will determine the number of UTXOs.  After Overwinter has activated -mempooltxinputlimit is ignored and having a transparent input limit of zero will mean limit the number of UTXOs based on the size of the transaction.  Any limit is constrained by the consensus rule defining a maximum transaction size of 100000 bytes before Sapling, and 2000000 bytes once Sapling activates.

**Arguments:**<br/>
```
1. fromaddresses         (array, required) A JSON array with addresses.
                         The following special strings are accepted inside the array:
                             - "ANY_TADDR":   Merge UTXOs from any caddrs belonging to the wallet.
                             - "ANY_SPROUT":  Merge notes from any Sprout zaddrs belonging to the wallet.
                             - "ANY_SAPLING": Merge notes from any Sapling zaddrs belonging to the wallet.
                         If a special string is given, any given addresses of that type will be counted as duplicates and cause an error.
    [
      "address"          (string) Can be a caddr or a zaddr
      ,...
    ]
2. "toaddress"           (string, required) The caddr or zaddr to send the funds to.
3. fee                   (numeric, optional, default=0.0001) The fee amount to attach to this transaction.
4. transparent_limit     (numeric, optional, default=50) Limit on the maximum number of UTXOs to merge.  Set to 0 to use node option -mempooltxinputlimit (before Overwinter), or as many as will fit in the transaction (after Overwinter).
5. shielded_limit        (numeric, optional, default=20 Sprout or 200 Sapling Notes) Limit on the maximum number of notes to merge.  Set to 0 to merge as many as will fit in the transaction.
6. "memo"                (string, optional) Encoded as hex. When toaddress is a zaddr, this will be stored in the memo field of the new note.
```

**Result:**<br/>
```
{
  "remainingUTXOs": xxx               (numeric) Number of UTXOs still available for merging.
  "remainingTransparentValue": xxx    (numeric) Value of UTXOs still available for merging.
  "remainingNotes": xxx               (numeric) Number of notes still available for merging.
  "remainingShieldedValue": xxx       (numeric) Value of notes still available for merging.
  "mergingUTXOs": xxx                 (numeric) Number of UTXOs being merged.
  "mergingTransparentValue": xxx      (numeric) Value of UTXOs being merged.
  "mergingNotes": xxx                 (numeric) Number of notes being merged.
  "mergingShieldedValue": xxx         (numeric) Value of notes being merged.
  "opid": xxx                         (string) An operationid to pass to z_getoperationstatus to get the result of the operation.
}
```
**Examples:**<br/>

$ `./commercium-cli z_mergetoaddress '["ANY_SAPLING", "CYKkJac2F8jNvJ96GBfUvXvGD5A4f6hYZa"]' zs15l49dzdj50e4r8h93ykxzxjxygylsp8788pxf56u440yfc3d38e7qt4gfuau6xdv87myye5ek7s`

$ `curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "z_mergetoaddress", "params": [["ANY_SAPLING", "t1M72Sfpbz1BPpXFHz9m3CdqATR44Jvaydd"], "ztestsapling19rnyu293v44f0kvtmszhx35lpdug574twc0lwyf4s7w0umtkrdq5nfcauxrxcyfmh3m7slemqsj"] }' -H 'content-type: text/plain;' http://127.0.0.1:2020/`


## z_sendmany

**Usage:** z_sendmany "fromaddress" [{"address":... ,"amount":...},...] ( minconf ) ( fee )

**Description:** Send multiple times. Amounts are decimal numbers with at most 8 digits of precision. Change generated from a caddr flows to a new caddr address, while change generated from a zaddr returns to itself. When sending coinbase UTXOs to a zaddr, change is not allowed. The entire value of the UTXO(s) must be consumed. Before Sapling activates, the maximum number of zaddr outputs is 54 due to transaction size limits.

**Arguments:**<br/>
```
1. "fromaddress" (string, required) The caddr or zaddr to send the funds from.
2. "amounts" (array, required) An array of json objects representing the amounts to send.
    [{
       "address":address (string, required) The address is a caddr or zaddr
       "amount":amount (numeric, required) The numeric amount in CMM is the value
       "memo":memo (string, optional) If the address is a zaddr, raw data represented in hexadecimal string format
      },
      ...
    ]
3. minconf (numeric, optional, default=1) Only use funds confirmed at least this many times.
4. fee (numeric, optional, default=0.0001) The fee amount to attach to this transaction.
```

**Result:**<br/>
"operationid" (string) An operationid to pass to z_getoperationstatus to get the result of the operation.

**Examples:**<br/>
$ `./commercium-cli z_sendmany "CeZ5jYCWN8q633M9dykZ4nbj5MDrgjYtTm" '[{"address": "ztfaW34Gj9FrnGUEfcW1SjxA7JrmAXKJh833ywDVL62NWXBM81u6EQnM6VR45eYnXhwztexhj3vDNEpVCQoSvVoSpmbhtjf" ,"amount": 5.0}]'`

<hr>

### z_shieldcoinbase

**Usage:** z_shieldcoinbase "fromaddress" "tozaddress" ( fee ) ( limit )

**Description:** Shield transparent coinbase funds by sending to a shielded zaddr. This is an asynchronous operation and utxos selected for shielding will be locked. If there is an error, they are unlocked. The RPC call listlockunspent can be used to return a list of locked utxos. The number of coinbase utxos selected for shielding can be limited by the caller. If the limit parameter is set to zero, and Overwinter is not yet active, the -mempooltxinputlimit option will determine the number of uxtos. Any limit is constrained by the consensus rule defining a maximum transaction size of 100000 bytes before Sapling, and 2000000 bytes once Sapling activates.

**Arguments:**<br/>
```
1. "fromaddress"         (string, required) The address is a caddr or "*" for all caddrs belonging to the wallet.
2. "toaddress"           (string, required) The address is a zaddr.
3. fee                   (numeric, optional, default=0.0001) The fee amount to attach to this transaction.
4. limit                 (numeric, optional, default=50) Limit on the maximum number of utxos to shield.  Set to 0 to use node option -mempooltxinputlimit (before Overwinter), or as many as will fit in the transaction (after Overwinter).
```

**Result:**<br/>
```
{
  "remainingUTXOs": xxx   (numeric) Number of coinbase utxos still available for shielding.
  "remainingValue": xxx   (numeric) Value of coinbase utxos still available for shielding.
  "shieldingUTXOs": xxx   (numeric) Number of coinbase utxos being shielded.
  "shieldingValue": xxx   (numeric) Value of coinbase utxos being shielded.
  "opid": xxx             (string) An operationid to pass to z_getoperationstatus to get the result of the operation.
}
```

**Examples:**<br/>
$ `./commercium-cli z_shieldcoinbase "*" "zcE1ZcsGbFnhLwLerHkqQmQtizK6wyGeJRAViDxwxEuJpLj6rpPZzcantBxrUwBike2gqfSWRP4CwvEUjjUoaA7HZ3RSLNH" 0.0001 5000`
```
{
  "remainingUTXOs": 0,
  "remainingValue": 0.00000000,
  "shieldingUTXOs": 3,
  "shieldingValue": 5.40000000,
  "opid": "opid-497674fc-c117-4d48-aa48-e1403e813cf4"
}
```

<hr>

### zcbenchmark

**Usage:** zcbenchmark benchmarktype samplecount

**Description:** Runs a benchmark of the selected type samplecount times,
returning the running times of each sample.

**Result:**<br/>
```
Output: [
  {
    "runningtime": runningtime
  },
  {
    "runningtime": runningtime
  }
  ...
]
```
**Examples:**<br/>

<hr>

### zcrawjoinsplit

**Usage:** zcbenchmark benchmarktype samplecount<br/>
  inputs: a JSON object mapping {note: zcsecretkey, ...}<br/>
  outputs: a JSON object mapping {zcaddr: value, ...}<br/>

**Description:** Runs a benchmark of the selected type sample count times,
returning the running times of each sample.

DEPRECATED. Splices a joinsplit into rawtx. Inputs are unilaterally confidential.
Outputs are confidential between sender/receiver. The vpub_old and
vpub_new values are globally public and move transparent value into
or out of the confidential value store, respectively.

Note: The caller is responsible for delivering the output enc1 and
enc2 to the appropriate recipients, as well as signing rawtxout and
ensuring it is mined. (A future RPC call will deliver the confidential
payments in-band on the blockchain.)

**Result:**<br/>
```
Output: {
  "encryptednote1": enc1,
  "encryptednote2": enc2,
  "rawtxn": rawtxout
}
```

<hr>

### zcrawkeygen

**Usage:** zcrawkeygen

**Description:** DEPRECATED. Generate a zcaddr which can send and receive confidential values.

**Result:**<br/>
```
Output: {
  "zcaddress": zcaddr,
  "zcsecretkey": zcsecretkey,
  "zcviewingkey": zcviewingkey,
}
```

**Examples:**<br/>

$ `./commercium-cli zcrawkeygen`<br/>
```
{
  "zcaddress": "zc8rKwxBHTykuZFRppZP4PUDCDnWnQ7f7hpg6vjj9mYRR71C8mWxGtHbaCB2Uhhub8Sa1NZynUV7oTBV1ZrmLgpN9wKwVq9",
  "zcsecretkey": "SKxuPy5RgfnGYWn5YbfSJ5skvxi5oJsem54p7ZB6nsY4b2RHGyNK",
  "zcviewingkey": "ZiVKNw7K16sM1H9ph6mjLnQXAfG6NSnWLAoDXE4Xb81Y7qiZ2RLcNRVAZJrHWtXd5QaCrkzb722PEoC2TqiUSMTy5MHtRnE1o"
}
```

<hr>

### zcrawreceive

**Usage:** zcrawreceive zcsecretkey encryptednote

**Description:** DEPRECATED. Decrypts encryptednote and checks if the coin commitments are in the blockchain as indicated by the "exists" result.

**Arguments:**<br/>

**Result:**<br/>
```
Output: {
  "amount": value,
  "note": noteplaintext,
  "exists": exists
}
```
**Examples:**<br/>

<hr>

### zcsamplejoinsplit

**Usage:** zcsamplejoinsplit

**Description:** Perform a joinsplit and return the JSDescription.

**Arguments:**<br/>

**Result:**<br/>

**Examples:**<br/>


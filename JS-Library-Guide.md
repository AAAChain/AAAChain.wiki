# JS Library Guide

## TestNet Nodes
> **node address formate**:  ws://[ip address]:[port]

> **eg**: ws://47.98.107.97:1013 

## Dev Environment Setup
**IDE Recommended** - WebStorm

**Package Management Tool** - NPM

** Dependency Packages Install** - Supporting JavaScript ES6
> npm install babel-core  --save-dev

> npm install babel-loader --save-dev

> npm install babel-preset-es2015 --save-dev

## AAA JS Library
**w3ajs-ws** - web socket javascript library

**How to install**
> npm install w3ajs
    
**w3ajs** - chain related operation javascript library

**How to install**
> npm install w3ajs

**Sample code**
```javascript
    import {Apis} from "w3ajs-ws";
    let {ChainStore, FetchChain, PrivateKey, key, TransactionBuilder} = require("w3ajs");
    
    let seed = "Let beautiful be a hello in the southwest of the cannon gun go them city the atmosphere from the wate";
    
    // generate private key from seed words
    let privatekey = PrivateKey.fromSeed( key.normalize_brainKey(seed) );
    // generate public key from private key
    let publickey = privatekey.toPublicKey();
    console.log(publickey.toPublicKeyString());
    
    let witness = "ws://47.98.107.96:31012";
    
    Apis.instance(witness, true).init_promise.then((res) => {
	    // get account by name
	    Apis.instance().db_api().exec( "get_account_by_name", [ name ]).then(function(account) {
		    console.log(account);
	    });
	    // create UIA 
	    ChainStore.init(false).then(() => {
		    do_create_asset(); // self-defined function to encapsulate the operations of creating user issued asset
	    });
    });
```
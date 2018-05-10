## AAAChain Ecosystem Tech Design

![arc](http://47.98.107.96:11111/ipfs/QmbQpmxgZdEaNf6MHBW6KH7DLaLEjESpZHPxJKtbGgfBpQ)

The Auth-Server is a conventional centralized app server plus backend database. It was utilized to create new accounts, authenticating existing accounts and store data related to login and account.

All data before being stored into server are encrypted or hashed first using user credential information by robust encryption algorithm on client side. Server will never touch user credential information like account name and password.

After authenticated and login successfully, login data will be retrieved from server to client app, even auth-server is down, user still can proceed to login successfully since login data has been there since the last login.

SDK is embed in our allied applications installed on thousands of phones, desktop computers and laptops. Users login into their AAA account through app authenticated by Auth-Sever, authorize app to collect data and share the revenue from the coming potential data auctions.

Collected data will be encrypted first, then store into our storage network. The storage network is composed of P2P storage nodes. Every piece of data has a unique identification after being stored in storage network. Through this unique ID, you will find that piece of data with that identification.

After one piece of data has been stored into storage network successfully,  a corresponding data asset will be created in AAA block chain. The data asset declares the immutable initial ownership of data in block chain, and can transfer to the other users by data asset transaction. The origin owner of one data asset will gain revenue from each transaction happened to the data asset. 
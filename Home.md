# Who we are

The core AAA dev team members are located at Beijing, Auckland and San Francisco. All members have at least 15 years development experience on various area, from operation system, compiler, backend, mobile..etc. Some starts working on blockchain related technology since 2015. 

Benefiting from global distributed team, we are working around the clock to make it happen early.

Consensus and trust, decentralization, corporation, motivation, those are the principle of blockchain technology, it is also the team culture of AAA dev team. 

Now, we are hiring top talents around global to join us!


# So far

In the past months, we have done:

- The core blockchain, which is based on graphene is basically ready.
- Increased the block size to hold more transactions for higher TPS
- Optimized for various network environment
- Adjust the witness for bulk data trading
- Internal test network is up and running
- Selected IPFS as discentralized data storage solution
- Designed the data on-chain solution
- Defined the ARC001 specification: "Transferable Data Cryptographic Standard"
- In AAA chain, define data asset as first class citizen.
- Implementing an web assembler VM in progress

Below are more details on some work

## Data Store on the chain

Previously, the blockchain solution are only used for transaction and ledger, the data are still stored in tradition database. In AAA, we believe the decentralized data storage is the key to to enable the infrastrauctures:

### Two Chains Solution

AAA will have two chains, one for the transaction and object databases, one for data content storage and access. The second one we call data nodes. The data index is stored in the first object database.  

In the current design, data node will be based on IPFS as underline storage facility, but can be replaced with other solution  later on.

### The Data Asset  

Data asset is the first-class citizen in AAA. 

 Data Asset class:

    owner: the owner of the data
    data_url:  the data content url, pointing to the data store
    data_hash: hash value of the data content
    data_size: the size, in byte
    data_key: the encrypted key, which is used to decrypt the data content, see the Data Security below

Data Asset operations:

    create_data_asset
    get_data_asset_by_owner
    search_data_asset
    transfer_data_asset

### The Data Chain Echo System

Reference the wiki here
[[AAA Data Chain Ecosystem Design]]


## Data Security

When store user data in the IFPS or similar infrastructure, we will face the data security issue. How to avoid unauthorized other user from access data? How to avoid malicious node in the AAA network to access data? More than that, how to easily transfer data asset in an safe way？

We defined a ARC001 specification: "Transferable Data Cryptographic Standard"

Please see the [[ARC 001: Transferable Data Cryptographic Standard]].


##  The VM and Smart Contract

The intension is to provide a VM to support end to end data platform DApps, from data collection, to data trading.
Security, data privacy, data asset transfer are main design goals, in the same time, keeping developers easy to write DApp is also focused. The more detail about VM and Smart Contract design will be on wiki shortly.

# What is next?

Currently, we are working on

- data encryption scenarios
- developing data node to support the data on-chain storage. 
- continue working on VM and smart contract
- starting the work on JS lib and mobile sdk

Once finished, the test network will open to public in June. 

Please check out: [[Development Roadmap]]


# Notice
Please notice the current open source version of AAA chain is behind our latest development version. 
This is to protect IP right in the early stage of project development, also, because some parts are under heavy redesign and refactor.

However, we will publish all the latest design doc and proposals in our wiki for community to review and involve.

# Thank you!

We at AAA foundation would like to give a big thank you to all our supporters and the community.
Although the work is incredibly hard, you trust are driving us forward.

Thank you again!

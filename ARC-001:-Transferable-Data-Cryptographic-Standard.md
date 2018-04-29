# ARC 001: Transferable Data Cryptographic Standard

  

## Summary:

Proposing a standard encryption and decryption process for data trading scenarios:

## Specification:

    class data_asset {   
	string  data_hash;  
	int     data_size;
	string  desc; 
	address owner;
	string encrypted_data_private_key;
	}

    function upload_data(byte[] encrypted_data) return (data_hash);
    function create_data_asset(string data_hash, string encrypted_data_private_key) return data_asset_id;
    function get_data_asset(string data_asset_id) return data_asset;
    function transfer_data_asset(string data_asset_id, address new_owner, string new_encrypted_data_private_key) return new_data_asset_id;
    function retrive_data(data_hash) return byte[] encrypted_data;  
  

## Rationale

The decentralized data storage system, including IPFS doesn't  ensure the data security. For the AAA infrastructure, we need to make sure the data uploaded on the chain can only be retrieved by the owner or his trusted users. Hence, we need to define a data Cryptographic standard during data sharing.
The covers following steps:
	- data content upload
	- data asset generation on the chain
	- data asset retrive
	- data asset tranfer
	- data content retrieve

## Scenarios

For data owner to upload data on-to chain:
-   generate data key pair (data_public_key, data_private_key)
-   encrypt data with data_public_key
-   encrypt data_private_key with data owner’s public key 
-   call AAA's upload_data() with encrypted_data, return the data_hash
-   call AAA's create_data_asset() with data_hash, and encrypte_data_private_key, return data_asset_id

For data owner to retrieve data from chain:
- call AAA's get_data_asset(), to retrieve the data_asset object
- call AAA's retrieve_data(), with data_hash from data_asset_object. this will return encrypted_data
- decrypt encrypted_data_private_key defined from data_asset, with owner's private key, to get the data_private_key
- decrypted the encrypted_data with data_private_key to get data content

For data transfer:
- call AAA's get_data_asset(), to retrieve the data_asset object want to transfer.
- decrypt encrypted_data_private_key defined from data_asset, with owner's private key, to get the data_private_key
- encrypt the data_private_key with receiving user's public key
- call AAA's transfer_data() with new_owner_address and above key, will return new data asset id
- the receiving user can call AAA's get_data_asset to access data.
  

## Use Cases
[TBA]
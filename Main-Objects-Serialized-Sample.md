# Main Object Serialized Sample 

All objects are serialized and stored in chain database. In order to have good and vivid understandings of objects, we collected some main objects' JSON samples here for viewing.

## User Issued Asset - UIA
```json
{
   "id": "1.3.1",
   "symbol": "EOS",
   "precision": 8,
   "issuer": "1.2.17",
   "options": {
       "max_supply": 10000000,
       "market_fee_percent": 0,
       "max_market_fee": 0,
       "issuer_permissions": 9,
       "flags": 0,
       "core_exchange_rate": {
           "base": {
               "amount": 10,
               "asset_id": "1.3.0"},
           "quote": {
               "amount": 10,
               "asset_id": "1.3.1"}},
       "whitelist_authorities": [],
       "blacklist_authorities": [],
       "whitelist_markets": [],
       "blacklist_markets": [],
       "description": "for testing purpose",
       "extensions": []
     },
   "dynamic_asset_data_id": "2.3.1"
}
```
## Block
```json
{
  "previous": "00000059ee4e0b5068e42465e678e3add907464f",
  "timestamp": "2018-05-07T03:43:00",
  "witness": "1.6.2",
  "transaction_merkle_root": "0000000000000000000000000000000000000000",
  "extensions": [],
  "witness_signature": "1f05822ff190df9be24b88202af977d4a4dbfc34fd08d7cce157075ca81eccc37e45ac5c30e8cedce7089934cfdb7240a80d30926add5c9e38c33c02c8d5e77ed4",
  "transactions": []
}
```

## Transaction - create user
```json
[
  {
    "id": "be315a794b1a92d81792d1179106645fdc6b5a40",
    "block_num": 13306,
    "trx_num": 0,
    "trx": {
      "ref_block_num": 13305,
      "ref_block_prefix": 585219848,
      "expiration": "2018-05-15T05:20:00",
      "operations": [
        [
          5,
          {
            "fee": {
              "amount": 514550,
              "asset_id": "1.3.0"
            },
            "registrar": "1.2.17",
            "referrer": "1.2.17",
            "referrer_percent": 0,
            "name": "tester-030",
            "owner": {
              "weight_threshold": 1,
              "account_auths": [],
              "key_auths": [
                [
                  "AAA8947d1AbGCQziiXzCAyeqFPGjGkURhimmKi3NvCcbUQ6qm74J1",
                  1
                ]
              ],
              "address_auths": []
            },
            "active": {
              "weight_threshold": 1,
              "account_auths": [],
              "key_auths": [
                [
                  "AAA8947d1AbGCQziiXzCAyeqFPGjGkURhimmKi3NvCcbUQ6qm74J1",
                  1
                ]
              ],
              "address_auths": []
            },
            "options": {
              "memo_key": "AAA8947d1AbGCQziiXzCAyeqFPGjGkURhimmKi3NvCcbUQ6qm74J1",
              "voting_account": "1.2.5",
              "num_witness": 0,
              "num_committee": 0,
              "votes": [],
              "extensions": []
            },
            "extensions": {}
          }
        ]
      ],
      "extensions": [],
      "signatures": [
        "1f5b88a7fe1cd55dc2ce2ec125ba0540cc5f8ec0accb869d3b6dd027d89fd642b459e08f1f53aa3e20b274bf2c83915dd31014063471b7c7c06d5fc70d8348532f"
      ],
      "operation_results": [
        [
          1,
          "1.2.38"
        ]
      ]
    }
  }
]
```
more is coming on the way...
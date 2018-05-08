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
more is coming on the way...
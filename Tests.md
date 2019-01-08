### Behavioral tests for ads-json-rpc

Behavioral tests for `ads-json-rpc` (JSON-RPC client for ADS) check that parameters are passed correctly to command-line `ads` client.

#### Requirements

* Behave 1.2.6+
* Modules:
  * behave
  * requests

#### Test

```
export PYTHONPATH=`pwd`
cd tests/ads_json_rpc/
behave
```
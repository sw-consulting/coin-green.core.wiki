1. Ensure that inbound\outbound traffic is allowed for TCP port 34558
2. Install libraries and tools
    - _sudo apt-get update_
    - _sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev libevent-dev_
    - _sudo apt-get install python2_
3. Create user _coingreen_ with primary group _coingreen_  
4. Add _coingreen_ user to _adm_ and _sudo_ groups
**All further steps shall be executed by coingreen user.**
5. Download CoinGreen ubuntu-binaries.zip at https://github.com/coin-green/coingreen/releases/tag/v2.0.0.8
6. Extract files to _/home/coingreen_. 
Check/set execution permissions (_chmod +x_) to _coingreend_, _coingreen-cli_, _coingree-tx_, _start.sh_, _util/rpcuser.py_
7. Execute _util/rpcuser.py coingreen_ 

    Sample output:
```
    String to be appended to coingreen.conf:
    rpcauth=coingreen:59a4dd294f929381e786359f22df686$3323963049e88cebf73f2458efa2c3a4287d2299e5efb7f162417b2116960a33
    Your password:
    LoUGX3-h9JbWHuOZh-kxkGzlTzewW4qJ3M_XwJcwI7o=
```

8. The password created will be RPC user password for user _coingreen_ and can be used for _coingreen-cli_ utility.
    
    _coingreen-cli_ and _coingreen-tx_ are bitcoing command-line utilities adopted for coingreen
    You may find relevant help and manuals elesewhere. 
> [coingeeen-cli help](https://chainquery.com/bitcoin-cli)

9. Open coingreen configuration file at _conf/coingreen.conf_, append string to configuration file as suggested above.
10. Uncomment and set the following properties in configuration file:
    _bind=<node ip address>:34558_       
    If you are using AWS pls note that it provides two ip addresses - external and internal.  **Internal** address shall be used in this property.
11. Configure connections to two existing nodes. _conf/coingreen.conf_  includes detailed explanation how to do it using _connect_ or _addnode_ commands. If you are configuring or maintaining several nodes please avoid circular references. 

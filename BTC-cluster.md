The idea is to have one or more bitcoind to act as deposit servers.
Each member is assigned a server.

In the existing code, this is daemon2 and BITCOIN

#### deploy part 1

1) First we setup two or more bitcoind servers. Each with their own RPC username, RPC user password, RPC listening port. We also ensure that RPC connection is received from the main php server and firewall rules are in place.

2) Check if _setup/util_generate_settings_file.php is there or not else grab _setup/util_generate_settings_file.php from dev-pl

3) check if _setup/config/generate-clustered-daemons-data, _setup/config/clustered_daemons_data_skeleton.php are there or not. If not, grab those from dev-pl

4) SSH to server, cd to /_setup/config

5) create clustered_daemons_data.ini containing the credentials. Here is an example for 5 nodes. Replace values used by me with server specific values.
```
[bitcoin-cluster-0]
bitcoind-user = bitcointest1
bitcoind-pass = bitcointest1
bitcoind-host = "127.0.0.1"
bitcoind-port = 10100
bitcoind-wallet-pass = no

[bitcoin-cluster-1]
bitcoind-user = bitcointest2
bitcoind-pass = bitcointest2
bitcoind-host = "127.0.0.1"
bitcoind-port = 10200
bitcoind-wallet-pass = no

[bitcoin-cluster-2]
bitcoind-user = bitcointest3
bitcoind-pass = bitcointest3
bitcoind-host = "127.0.0.1"
bitcoind-port = 10300
bitcoind-wallet-pass = no

[bitcoin-cluster-3]
bitcoind-user = bitcointest4
bitcoind-pass = bitcointest4
bitcoind-host = "127.0.0.1"
bitcoind-port = 10400
bitcoind-wallet-pass = no

[bitcoin-cluster-4]
bitcoind-user = bitcointest5
bitcoind-pass = bitcointest5
bitcoind-host = "127.0.0.1"
bitcoind-port = 10500
bitcoind-wallet-pass = no
```
6) run
```
/usr/bin/php -f generate-clustered-daemons-data
```
7) You should see output saying that file has been created. Update the original file.

8) You will see a file clustered_daemons_data.php, the content will be something like
```
<?php

/*******
 * do not edit by hand, update _setup/config/clustered_daemons_data_skeleton.php
 * and _setup/config/clustered_daemons_data.ini and run _setup/config/generate-clustered-daemons-data.php
 */
$CLUSTER_SETTINGS = array(
    "BTC"=>array(
        "bitcoin-cluster" => array(
            0 => ["bitcoind-user"=>"bitcointest1","bitcoind-pass"=>"bitcointest1","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10100","bitcoind-wallet-pass"=>""],
            1 => ["bitcoind-user"=>"bitcointest2","bitcoind-pass"=>"bitcointest2","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10200","bitcoind-wallet-pass"=>""],
            2 => ["bitcoind-user"=>"bitcointest3","bitcoind-pass"=>"bitcointest3","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10300","bitcoind-wallet-pass"=>""],
            3 => ["bitcoind-user"=>"bitcointest4","bitcoind-pass"=>"bitcointest4","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10400","bitcoind-wallet-pass"=>""],
            4 => ["bitcoind-user"=>"bitcointest5","bitcoind-pass"=>"bitcointest5","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10500","bitcoind-wallet-pass"=>""],
        ),
    ),
);
/*****
 * NOTE: do not change any offset or modify. That will mess up the member_id, daemon number mapping.
 * You should only add
 */
/*****
 * Last updated on: 2017-04-11
 */
```
copy this to /config

9) If you want, you can move _setup/config/clustered_daemons_data.ini to a safe place till it is required again.

XXXX
So, we generate config/clustered_daemons_data.php via script (remove from git tracking)

setup: util code to generate settings file from skeleton file and ini file
https://github.com/uipldev/bitmarket.pl/commit/3ad5cbdfcbc2b34e6467ebc3f22e482202213ca7

ticket 23962: support to generate config file for BTC clustering
https://github.com/uipldev/bitmarket.pl/commit/9115ea5e682a11ab853a760bd02e43cce2b21b95



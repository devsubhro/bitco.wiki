The idea is to have one or more bitcoind to act as deposit servers.
Each member is assigned a server during registration and that server is used for that member unless another server is assigned.

This means, server is not assigned on the fly. Consider two servers and 3 members:

* t1 - m1 is assigned s1
* t2 - m1 is assigned s2
* t3 - m2 is assigned s2
* t4 - m3 is assigned s2
* t5 - m3 is assigned s1
* t6 - m2 is assigned s1

So both s1 and s2 ends up having the named accounts deposit_s1, deposit_s2, deposit_s3 which is the situation we want to avoid. We want to reduce the accounts in a server and so distribute across multiple servers.

We use round robin mode.

* m1 gets s0
* m2 gets s1
* m3 gets s0
* m4 gets s1

etc

In the existing code, this is daemon2 and BITCOIN

#### deploy part 1

1) First we setup two or more bitcoind servers. Each with their own RPC username, RPC user password, RPC listening port. We also ensure that RPC connection is received from the main php server and firewall rules are in place.

2) Encrypt the wallets with passphrases

3) Check if _setup/util_generate_settings_file.php is there or not else grab _setup/util_generate_settings_file.php from dev-pl

4) check if _setup/config/generate-clustered-daemons-data, _setup/config/clustered_daemons_data_skeleton.php are there or not. If not, grab those from dev-pl

5) SSH to server, cd to /_setup/config

6) create clustered_daemons_data.ini containing the credentials. Here is an example for 5 nodes. Replace values used by me with server specific values.
```
[bitcoin-deposit-cluster-0]
bitcoind-user = bitcointest1
bitcoind-pass = bitcointest1
bitcoind-host = "127.0.0.1"
bitcoind-port = 10100
bitcoind-wallet-pass = n

[bitcoin-deposit-cluster-1]
bitcoind-user = bitcointest2
bitcoind-pass = bitcointest2
bitcoind-host = "127.0.0.1"
bitcoind-port = 10200
bitcoind-wallet-pass = n

[bitcoin-deposit-cluster-2]
bitcoind-user = bitcointest3
bitcoind-pass = bitcointest3
bitcoind-host = "127.0.0.1"
bitcoind-port = 10300
bitcoind-wallet-pass = n

[bitcoin-deposit-cluster-3]
bitcoind-user = bitcointest4
bitcoind-pass = bitcointest4
bitcoind-host = "127.0.0.1"
bitcoind-port = 10400
bitcoind-wallet-pass = n

[bitcoin-deposit-cluster-4]
bitcoind-user = bitcointest5
bitcoind-pass = bitcointest5
bitcoind-host = "127.0.0.1"
bitcoind-port = 10500
bitcoind-wallet-pass = n
```
7) run
```
/usr/bin/php -f generate-clustered-daemons-data
```
8) You should see output saying that file has been created. Update the original file.

9) You will see a file clustered_daemons_data.php, the content will be something like
```
<?php

/*******
 * do not edit by hand, update _setup/config/clustered_daemons_data_skeleton.php
 * and _setup/config/clustered_daemons_data.ini and run _setup/config/generate-clustered-daemons-data.php
 */
$CLUSTER_SETTINGS = array(
    "BTC"=>array(
        "deposit_daemons" => array(
            0 => ["bitcoind-user"=>"bitcointest1","bitcoind-pass"=>"bitcointest1","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10100","bitcoind-wallet-pass"=>"n"],
            1 => ["bitcoind-user"=>"bitcointest2","bitcoind-pass"=>"bitcointest2","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10200","bitcoind-wallet-pass"=>"n"],
            2 => ["bitcoind-user"=>"bitcointest3","bitcoind-pass"=>"bitcointest3","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10300","bitcoind-wallet-pass"=>"n"],
            3 => ["bitcoind-user"=>"bitcointest4","bitcoind-pass"=>"bitcointest4","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10400","bitcoind-wallet-pass"=>"n"],
            4 => ["bitcoind-user"=>"bitcointest5","bitcoind-pass"=>"bitcointest5","bitcoind-host"=>"127.0.0.1","bitcoind-port"=>"10500","bitcoind-wallet-pass"=>"n"],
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

10) If you want, you can move _setup/config/clustered_daemons_data.ini to a safe place till it is required again.

#### deploy part 2

1) SSH to server, cd to /include, open common.php

2) look for
```
include ROOT . "/include/bitcoin.php";
```
after that add
```
/*****
 * sng:17/mar/2017
 * we now use clustering for bitcoin daemons and do not communicate directly
 */
include ROOT . "/class/BitcoindCluster.php";
```
save the file

3) open crypto.php

4) in the array
```
$CRYPTO = array(
    "BTC" => array(
	"deposits" => true,
        ...
        "swap_min" => xxx,
```
add the following
```
"deposit_daemon_cluster"=>new BitcoindCluster("BTC"),
```
so that the thing is like this
```
$CRYPTO = array(
    "BTC" => array(
	"deposits" => true,
	"withdrawals" => true,
        "allow_transfer" => true,
	"invest" => false,
	"swap" => true,
	"swap_min" => xxx,
        "deposit_daemon_cluster"=>new BitcoindCluster("BTC"),
	"daemon" => new jsonRPCClient($SETTINGS["bitcoind1"]),
...
...
```
save the file

5) grab the file _setup/test-btc-cluster.php from dev-pl and deploy to _setup

6) cd to /_setup and run
```
/usr/bin/php -f test-btc-cluster.php
```
The output will be
```
-Trying unlocking cluster 0 with pass k3zpEMnTHuBfwdhtwN6f                                                                         
wallet unlocked!                                                                                                                            
Keypool refilled                                                                                                                            
Wallet locked                                                                                                                               
Array                                                                                                                                       
(                                                                                                                                           
    [version] => 140000                                                                                                                     
    [protocolversion] => 70015                                                                                                              
    [walletversion] => 130000                                                                                                               
    [balance] => 0                                                                                                                          
    [blocks] => 1117611                                                                                                                     
    [timeoffset] => 0                                                                                                                       
    [connections] => 8
    [proxy] => 
    [difficulty] => 858585.26862249
    [testnet] => 1
    [keypoololdest] => 1491907236
    [keypoolsize] => 101
    [unlocked_until] => 0
    [paytxfee] => 0.002
    [relayfee] => 1.0E-5
    [errors] => Warning: unknown new rules activated (versionbit 28)
)
----------Done.

----------Trying unlocking cluster 1 with pass k3zpEMnTHuBfwdhtwN6f
wallet unlocked!
Keypool refilled
Wallet locked
Array
(
    [version] => 140000
    [protocolversion] => 70015
    [walletversion] => 130000
    [balance] => 0
    [blocks] => 1117611
    [timeoffset] => 0
    [connections] => 8
    [proxy] => 
    [difficulty] => 858585.26862249
    [testnet] => 1
    [keypoololdest] => 1491907324
    [keypoolsize] => 101
    [unlocked_until] => 0
    [paytxfee] => 0.002
    [relayfee] => 1.0E-5
    [errors] => Warning: unknown new rules activated (versionbit 28)
)
----------Done.

----------Trying unlocking cluster 2 with pass k3zpEMnTHuBfwdhtwN6f
wallet unlocked!
Keypool refilled
Wallet locked
Array
(
    [version] => 140000
    [protocolversion] => 70015
    [walletversion] => 130000
    [balance] => 0
    [blocks] => 1117611
    [timeoffset] => 0
    [connections] => 8
    [proxy] => 
    [difficulty] => 858585.26862249
    [testnet] => 1
    [keypoololdest] => 1491907335
    [keypoolsize] => 101
    [unlocked_until] => 0
    [paytxfee] => 0.002
    [relayfee] => 1.0E-5
    [errors] => Warning: unknown new rules activated (versionbit 28)
)
----------Done.

----------Trying unlocking cluster 3 with pass k3zpEMnTHuBfwdhtwN6f
wallet unlocked!
Keypool refilled
Wallet locked
Array
(
    [version] => 140000
    [protocolversion] => 70015
    [walletversion] => 130000
    [balance] => 0
    [blocks] => 1117611
    [timeoffset] => 0
    [connections] => 8
    [proxy] => 
    [difficulty] => 858585.26862249
    [testnet] => 1
    [keypoololdest] => 1491907365
    [keypoolsize] => 101
    [unlocked_until] => 0
    [paytxfee] => 0.002
    [relayfee] => 1.0E-5
    [errors] => Warning: unknown new rules activated (versionbit 28)
)
----------Done.

----------Trying unlocking cluster 4 with pass k3zpEMnTHuBfwdhtwN6f
wallet unlocked!
Keypool refilled
Wallet locked
Array
(
    [version] => 140000
    [protocolversion] => 70015
    [walletversion] => 130000
    [balance] => 0
    [blocks] => 1117611
    [timeoffset] => 0
    [connections] => 8
    [proxy] => 
    [difficulty] => 858585.26862249
    [testnet] => 1
    [keypoololdest] => 1491907370
    [keypoolsize] => 101
    [unlocked_until] => 0
    [paytxfee] => 0.002
    [relayfee] => 1.0E-5
    [errors] => Warning: unknown new rules activated (versionbit 28)
)
----------Done.

```

Note: since we have not removed daemon2 and daemon in /include/crypto.php, the changes will not have any effect.

#### deploy part 3
1) ???

XXXX
So, we generate config/clustered_daemons_data.php via script (remove from git tracking)

setup: util code to generate settings file from skeleton file and ini file
https://github.com/uipldev/bitmarket.pl/commit/3ad5cbdfcbc2b34e6467ebc3f22e482202213ca7

ticket 23962: support to generate config file for BTC clustering
https://github.com/uipldev/bitmarket.pl/commit/9115ea5e682a11ab853a760bd02e43cce2b21b95
ticket ticket 23962: tweak, corrected variable name 
https://github.com/uipldev/bitmarket.pl/commit/4d6dcee6476fec2d3af4b30873f401af0f379af6
ticket 23962: tweak, updated ctor code to reflect the new config format
https://github.com/uipldev/bitmarket.pl/commit/6fcae5a72c91174d8554543a6a25391ca11743b6

ticket 23962: support for testing BTC cluster 
https://github.com/uipldev/bitmarket.pl/commit/974c4172b7fa1ab58b5743951b90c9078c966340
ticket 23962: provided test method in the cluster object and updated the test code to use the test method
https://github.com/uipldev/bitmarket.pl/commit/8a14e091a8dd22a8cfa3ac8651fe51321351846b
ticket 23962: updated code to test encrypted wallet
https://github.com/uipldev/bitmarket.pl/commit/1ab3499731130ee570c14c33956448f76b1cf1f4

ticket 23962: initial code for bitcoind cluster 
https://github.com/uipldev/bitmarket.pl/commit/e580ba3e9b40b464880d913b26bde1ced954b5ed
XXXX

ticket 23962: support to get the deposit daemon assigned to a member
https://github.com/uipldev/bitmarket.pl/commit/df07040c6b03ec967102bbe791323ae17d64ab68
ticket 23962: support to get the deposit daemon assigned to a member
https://github.com/uipldev/bitmarket.pl/commit/0e491e27a03d383fe5208105943835b3d639a6ec

ticket 23962:we keep daemon2 for charity
https://github.com/uipldev/bitmarket.pl/commit/d09daf4ab606efe44ec248065c230ab48447a34e

ticket 23962: updated code to support cluster of deposit daemons
https://github.com/uipldev/bitmarket.pl/commit/1a9fb1793df48988bf26b9ab2d4fcbf6ae48daaf

ticket 23962: support to get total balance in the deposit cluster for default account
https://github.com/uipldev/bitmarket.pl/commit/55831551a350530d2d134f39b5a1a29f4f11f113 [remove]

ticket 23962: updated code to use deposit cluster
https://github.com/uipldev/bitmarket.pl/commit/1468f68c711b7c92495cd388fb1c0cd124da86ca [remove]

ticket 23962: updated code to support deposit cluster
https://github.com/uipldev/bitmarket.pl/commit/d7f071d729e9bfda9051d86d09b5c28199c52dc7
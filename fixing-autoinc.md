#### The idea
The tables are always indexed by an integer column, whose name is created by adding the ```_id``` suffix to the table name. This column has the AUTO_INCREMENT property, so that **newly inserted rows have consecutive identifiers**. This approach allows for unified database access methods from the PHP code and easy index management.

All important database tables are using the InnoDB table engine so that proper MySQL transactions can be used.
 
However, to ensure **optimal InnoDB performance, rows from several tables are archived, so that the memory usage of InnoDB key pool is kept as low as possible**.

An archive table is created with the ```archive­_``` prefix added to the main table name and uses the MyISAM engine. Apart from that, the archive table has identical fields as the main table.

The idea is that rows which describe inactive objects (such as closed market orders, old transactions etc.) are moved to the archive table which is used only for reads, whereas rows describing active objects are stored in the operational InnoDB table.

Consider the table test_table which is innodb table and whose primary key test_table_id is set as autoinc. Suppose it has the following records
```
test_table_id item
1             a
2             b
3             c
autoinc is 4
```
Now suppose rec 3 is deleted.
```
test_table_id item
1             a
2             b
autoinc is 4
```
As autoinc is still 4, this is not a problem. However, assume that for some reason, mysql is restarted. Then we will have
```
test_table_id item
1             a
2             b
autoinc is 3 because the highest value of pk is 2
```
Even this is not a problem. However, if records are deleted from the main table to be kept in an archive table, we have a problem. Consider the following:
```
test_table
test_table_id item
1             a
2             b
3             c
autoinc is 4

archive_test_table
test_table_id item
autoinc is 1
```
Now suppose all records are archived.
```
test_table
test_table_id item
autoinc is 4

archive_test_table
test_table_id item
1             a
2             b
3             c
autoinc is 4
```
Now mysql is restarted and we have:
```
test_table
test_table_id item
autoinc is 1

archive_test_table
test_table_id item
1             a
2             b
3             c
autoinc is 4
```
Now a new record is inserted.
```
test_table
test_table_id item
1             d
autoinc is 2

archive_test_table
test_table_id item
1             a
2             b
3             c
autoinc is 4
```
When the archiving code tries to archive item d, it fails because the pk is same. Moreover, the way archiving code is written, it does not check whether the INSERT failed and it blindly DELETE the record from the main table leading to data loss.
***

trade_fiatcrypto [fixed] , 

cryptotradingdesk_fiatcrypto , 

ethereum_ETC_deposit , 

ethereum_ETC_internal_transfer , 

ethereum_ETH_deposit , 

ethereum_ETH_internal_transfer

**event**

/var/www/html/bitmarket/code/include/margin.php
line 645
line 785

/var/www/html/bitmarket/code/include/operations.php
line 1386


**graph_fiatcrypto**

/var/www/html/bitmarket/code/batch/fix-graph
line 25

/var/www/html/bitmarket/code/batch/graph
line 36

/var/www/html/bitmarket/code/batch/graph2
line 646
line 648

/var/www/html/bitmarket/code/batch/graph3
line 35

/var/www/html/bitmarket/code/batch_gettext/graph2.php
line 582

/var/www/html/bitmarket/code/batch_gettext/graph3.php
line 35

/var/www/html/bitmarket/code/include/operations.php
line 1293

**graph_swap**

/var/www/html/bitmarket/code/batch/graph2
line- 648

/var/www/html/bitmarket/code/batch_gettext/graph2.php
line - 582


**history**

/var/www/html/bitmarket/code/batch/depositc
line - 124 , 199

/var/www/html/bitmarket/code/batch/depositc-ether
line - 375

/var/www/html/bitmarket/code/batch/pp-check
line - 110

/var/www/html/bitmarket/code/batch_gettext/depositc.php
line - 54

/var/www/html/bitmarket/code/batch_gettext/konkurs-end.php
line - 44 , 55

/var/www/html/bitmarket/code/bluemedia.php
line - 102

/var/www/html/bitmarket/code/cancel_EUR.php
line - 34

/var/www/html/bitmarket/code/cancel_PLN.php
line - 37

/var/www/html/bitmarket/code/cancel_crypto.php
line - 37

/var/www/html/bitmarket/code/cancel_crypto_delayed.php
line - 40

/var/www/html/bitmarket/code/cancel_egopay.php
line - 35

/var/www/html/bitmarket/code/cancel_t.php
line - 35

/var/www/html/bitmarket/code/confirm_t.php
line - 45

/var/www/html/bitmarket/code/dotpay.php
line - 40

/var/www/html/bitmarket/code/glizdzin/cancel_withdraw_crypto_delayed.php
line - 41

/var/www/html/bitmarket/code/glizdzin/skrill.php
line - 46

/var/www/html/bitmarket/code/glizdzin/transfer.php
line - 57

/var/www/html/bitmarket/code/glizdzin/twofactor.php
line - 49

/var/www/html/bitmarket/code/glizdzin/verify.php
line - 55

/var/www/html/bitmarket/code/glizdzin/withdraw_pp.php
line - 86 , 134

/var/www/html/bitmarket/code/include/bitcogame.php
line - 372 , 520 , 799 , 1214 , 1230 , 1251

/var/www/html/bitmarket/code/include/operations.php
line -29

/var/www/html/bitmarket/code/ipn/egopay.php
line - 48

/var/www/html/bitmarket/code/ipn/test
line - 48

/var/www/html/bitmarket/code/platnosci.php
line - 55

/var/www/html/bitmarket/code/transfer.php
line - 199

/var/www/html/bitmarket/code/withdraw_EUR.php
line - 173

/var/www/html/bitmarket/code/withdraw_PLN.php
line - 339

/var/www/html/bitmarket/code/withdraw_PLN2.php
line - 308

/var/www/html/bitmarket/code/withdraw_PLN_fast.php
line - 203

/var/www/html/bitmarket/code/withdraw_crypto.php
line - 297 , 447 , 559

/var/www/html/bitmarket/code/withdraw_egopay.php
line - 158


**history_aggregate** [marcin will handle this]

**login**

/var/www/html/bitmarket/code/login.php
line 141
line 203

/var/www/html/bitmarket/code/login2.php
line 100
line 156

**margin_fiatcrypto**

/var/www/html/bitmarket/code/include/margin.php
line 147
line 246
line 672
line 738

**margin_history**

/var/www/html/bitmarket/code/api2/index.php
line 2640
line 2749

/var/www/html/bitmarket/code/include/margin.php
line 702
line 714

/var/www/html/bitmarket/code/konkurs.php
line 81

/var/www/html/bitmarket/code/konkurs_x.php
line 34

/var/www/html/bitmarket/code/margin_add.php
line 68

/var/www/html/bitmarket/code/margin_sub.php
line 86

**margin_operation**

/var/www/html/bitmarket/code/include/operations.php
line - 1443

**margin_turnaround**

/var/www/html/bitmarket/code/batch/_/margin_turnaround
line - 24 , 38

/var/www/html/bitmarket/code/include/margin.php
line - 629 , 736


**market_fiatcrypto**

/var/www/html/bitmarket/code/include/operations.php
line 268
line 523
line 700
line 776
line 1544


**market_turnaround**

/var/www/html/bitmarket/code/batch/_/turnaround
line - 27 , 39

/var/www/html/bitmarket/code/include/operations.php
line - 1483 , 1495

**tradingdesk_fiatcrypto**

/var/www/html/bitmarket/code/glizdzin2/class/MemberTradingdeskLimit.class.php
line 26

/var/www/html/bitmarket/code/include/tradingdesk.php
line 411
line 412

**withdraw**

/var/www/html/bitmarket/code/api2/index.php
line - 1042 , 1088 , 1281 , 1496 , 1696 , 1872 

/var/www/html/bitmarket/code/glizdzin/skrill.php
line - 85

/var/www/html/bitmarket/code/glizdzin/transfer.php
line - 133

/var/www/html/bitmarket/code/glizdzin/twofactor.php
line - 104

/var/www/html/bitmarket/code/glizdzin/verify.php
line - 128

/var/www/html/bitmarket/code/include/tradingdesk.php
line - 625 , 666 , 947 , 988

/var/www/html/bitmarket/code/transfer.php
line - 182

/var/www/html/bitmarket/code/withdraw_EUR.php
line - 165

/var/www/html/bitmarket/code/withdraw_PLN.php
LINE - 331

/var/www/html/bitmarket/code/withdraw_PLN2.php
LINE - 300

/var/www/html/bitmarket/code/withdraw_PLN_fast.php
LINE - 195

/var/www/html/bitmarket/code/withdraw_crypto.php
LINE - 289 , 439 , 551

/var/www/html/bitmarket/code/withdraw_egopay.php
LINE - 150
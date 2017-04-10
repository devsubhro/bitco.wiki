```
Hi Sng,

 

We need a potential additional guy to improve the team (you + SH), to be ready OR to be faster in many things, we have to do it next weeks (and to maintain them in next months), as listed below.

 

REMAINING THINGS:

We have to finish very fast a lot of things which are outstanding:

    Version for China
    SQL optimizing and replication
    Wallet cluster of btc
    Ethereum family implementation (including tokens like DAO, Iconomi, Golem)
    Changes in margin trading

NEW REQUIREMENTS:

    Version for Japan, including integration with Japanese banking system
    Installation of SegWit in the system for LTC
    Installation of another node of Bitcoin for Bitcoin Unlimited
    Installation of SegWit in the system for BTC
    Implementations of Stellar, Zcash, Lisk, Ripple, DASH on our exchange
    Version for India, including integration with Indian banking system and payment processors
    Clustering of the system to enable HA
    Writing smart contracts for Ethereum system, including activity in forums
    Writing Jscript code for assets in the Stellar system

```
```
Hi Guys,

 

The Japanese version must be sooner than the Chinese version, but obviously we can use the job was recently made at the Chinese website.

We have two possibilities to run it:

    As https://jp.bitmarket.net – simply adding JPY markets and Japanese translations and integration to the Japaneses banks system at the deposits/withdrawals (DEPOSIT JPY and WITHDRAW JPY and WITHRAW JPY FAST)

Or

    https://www.coinobay.jp – by using the additional infrastructure which we prepare for Chinese rollout.

 

We have the assumptions as below:

    We want to have it in Japanese language, we will prepare the relevant translations ASAP
    We have to be prepared for the large trading volume

    Ethereum system (ETH + tokens) “must be”, so we have to finish the previous job
    Additional HTML5 website is needed like www.bitcantor.pl, where a customer can do simpler exchange (similar like at ideas of tradingdesk and crypto-tarding methods) – so named “cantor” not as the maker/taker, but in the fixed price including the operational fee (like the merchant module on capitalDIGI at crowdondigi.com). There should be used all your previous experience at tradinddesk and cryptotradingdesk methods and at merchant modules in capitalDIGI:

 

Registration and signing in

 

    Using the registered account from the exchange (in integration with point A. or point B.) account or creating a new account for the whole system (in integration with point A. or point B.) – like for www.litemine.pl  
    2FA is used

 

Limits

 

    Defined in the administration panel (similar like for cryptotrading method) – for a transactions, for a day, for a month and for a year

 

Balances

 

    Common balances on such an above cantor and exchange of the single user

 

 

Exchange

 

       Purchase BTC
     
    1. Specify BTC purchase amount and the address where you want to withdraw it (or to the user’s balance)
    2. Check is it the sufficient amount of JPY on the balance, if not - make a deposit JPY and wait for accounting
    3. If the relevant amount on the user’s deposit - choose the BTC address from  (or to the user’s balance) and exchange at the proposed rate
    3. Make a transfer or do it from the user’s balance
    4. Waiting for payment or do it from the user’s balance
    5. Instant transfer of BTC to the address or to the user’s balance
     
    Sale BTC
    1. Specify BTC sale amount and confirm the proposed rate
    2. Check is it the sufficient amount of BTC on the balance, if not - make a deposit BTC and wait for 1 confirmation
    3. If the relevant amount on the user’s deposit - choose JPY withdrawal method (or to the user’s balance) and exchange at the proposed rate
    4. Instant transfer

 

Additional weblink from the cantor app to the exchange website and vice versa.

 

BTC (other cryptocurrencies in the future) Wallet

 

    This is also a wallet with possibilities to check the balance, deposit and transfer, a list of nicknames for addreses, etc., showing the QR code for deposit and sending the BTC  – so similar kind of features like https://www.bitmarket.net/account.php but on the above HTML5 app (obviously without trading on the exchange, API keys)

 

Please let me know what is possible from you (including new guys in Indian team) as above?

Especially Marcin please also comment it and make some suggestions to SNG.

The above job is “not be or not to be” for us and ETA must be very soon. ETA as the completed and final solution, not the solution is full of issues and must be resolved with many weeks later.

Please send me proposition of such ETA.

 

The another question is the idea of SQL optimization and have replication N+2 in the system ASAP. So please include it in above ETA.

 

I suppose point D. needs additional calculation, so I am adding Saps to this conversation, but many things are prepared in our system to be done soon.
```
```
And one more important thing – JPY/BTC market must be liquid (be based on our PLN market like EUR on www.bitmarket.net )
```
```
Mariusz

1) I assume that there will be two version of the site - English and Japanese ?

2) What will be the URL of the Japanese version ?

3) What will be the URL of the English version ?
```
```
Hi SNG,

As I wrote - we have two possibilities to run it - and we are awaiting your decision what is better - and I suppose you have to discuss it with Marcin in details:

A.    As https://jp.bitmarket.net – simply adding JPY markets and Japanese translations and integration to the Japaneses banks system at the deposits/withdrawals (DEPOSIT JPY and WITHDRAW JPY and WITHRAW JPY FAST)
Or
B.    https://www.coinobay.jp – by using the additional infrastructure which we prepare for Chinese rollout

In the variant A. - www.bitmarket.net is in English, but https://jp.bitmarket.net will be in Japanese.
In the variant B. - www.coinobay.jp will be only in Japanese.

BUT, we are awaiting your recommendations about variant A or variant B.
```
```
This is the correction to this specified process of exchange in the "cantor" mode:

•    Purchase BTC
•    1. Specify BTC purchase amount
•    2. Check is it the sufficient amount of JPY on the balance, if not - make a deposit JPY and wait for accounting
•    3. If the relevant amount on the user’s deposit – enter (or choose from the list) the BCT address where you want to withdraw it (or to the user’s balance)
•    4. Propose the rate (similar like in crypto-/tradingdesk methods) and after acceptance - exchange it at the proposed rate
•    5. Instant transfer of BTC to the address or to the user’s balance
•     
•    Sale BTC
•    1. Specify BTC sale amount
•    2. Check is it the sufficient amount of BTC on the balance, if not - make a deposit BTC and wait for 1 confirmation
•    3. If the relevant amount on the user’s deposit - choose JPY withdrawal method (or to the user’s balance)
•    4. Propose the rate (similar like in crypto-/tradingdesk methods) and after acceptance - exchange it at the proposed rate
•    5. Instant transfer of JPY as chosen withdrawal method or to the user’s balance 
```
```
Hi,

If you ask me I would go with B to avoid all similarities with current
production, I chose order&method above other options,
but it's possible to just delegate a subdomain of "jp" too.

It also depends on fututre plans and exectations.

I will ask Mariusz some questions and then we will have good background.

I will talk to SNG on Monday to discuss both options in details.
```
```
Thanks Marcin,

From the need of liquidity for JPY markets probably the fast track is jp. subdomain - it can be done similar like EUR market on Bitmarket, because no replication is still alive.

We can discuss it today, no problem.
  
Mariusz
```
```
Mariusz

Apologies for raising the question, but could you kindly elaborate what is meant by 'liquidity' with respect to the Japanese market?

Do you mean run Japanese operation in same database that is used for Polish operation so that you can have have access to the BTCs already there?

Regards
SNG
```
```
It is similar like on the market EUR. It means there is the same base of
orders from PLN, but after price transformation by forex.
Such EUR market is a "ghost" market on the PLN market (so named in Michau's
code). So the JPY market taker sometimes gets PLN maker's offer after forex
transformation. And vice versa - sometimes PLN market taker sometimes gets
EUR maker's offer after forex transformation.

Adding JPY on Bitmarket.net must be done similar like EUR above.

JPY markets on coinobay.com (coiobay.exchange) must also based on the
database (and execution) on PLN from bitmarket.net (as above), although
there will be on another (second) server. So the replication of the database
is needed between two servers. Similar like for previously planned CNY
markets.
```
```
And this is a result of the EUR liquidity on bitmarket.net:
- deep order book
- possibility to get orders from PLN market on EUR market (the customer
doesn't see it as PLN) - as in the attachment.
EUR-liquidity.pdf
```
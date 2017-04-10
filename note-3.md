```
Mariusz,

I need a little more explanation of what you mentioned here.
Please kindly elaborate.

Let's assume that we have:

bitmarket.pl
bitmarket.cn
bitmarket.jp

every market has it's own and separate core infrastructure.

What's coinobay.exchange's purpose in this scheme ?
You want to have some sort of separate interface to all 3
markets mentioned above ?
```
```
We will have:
- one server - bitmarket.pl + bitmarket.net (as today)
- the second server coinobay.com (or coinobay.exchange) also located in our datacenter

Coinobay.com is based on liquidity from bitmarket.pl (similar like EUR is based on PLN).
Coinobay.com have several different languages in the one domain like other leading exchanges in the world - look at www.okcoin.cn where a trader can simply change the interface between CN and EN.
So on coinobay.com we will be ready to serve business for UA, JP, IN, CN and other countries in the world, still as single www.coinobay.com from Europe.

When anybody from us will contract a license from us to operate/manage/host the domestic infrastructure (for example from Japan) then he will have the national domain and independent infrastructure (for example www.coinobay.cn).

In this way by building www.coinobay.com at the Japanese case, in practise we will have the infrastructure for all international markets (CN, JP, IN, etc) as hosted by us (not provided by domestic partners).
Obviously if any international partner (for example in China or in India) will have the infrastructure which he totally controls himself by his sysadmins and developers then we will provide the source code (under license) for building the domestic system (for example coinobay.cn or coinobay.jp) 
Currently Japanese partner doesn’t contract a license from us (similar like Chinese partner), so the solution of www.coinobay.com is only one way to run CNY or JPY markets.

I hope everything above is clear.
Please let me know if any next question.

Regards,

Mario
```

```
sng:
the languages are independent from the fiats and cryptos that are shown
```
# Welcome to the LOC-Extension wiki!

Cryptocurrencies, bitcoin and altcoins are all the rage. Lots of people are discovering them for the first time. After buying their first bitcoin they might get a bit more adventurous and trade some of their bitcoin for the latest must-have altcoin. Then they think it would be a good idea to track their holdings in a spreadsheet. At that point they don't really want to have to manually update the prices in the spreadsheet. That's where the LOC Extension comes in.

It was inspired by SMF Extension which gets stock prices from Yahoo and other sources. The current version of LOC Extension only gets prices from Poloniex.

The very first version (0.0.1) used an external API wrapper. This has some advantages
* the extension is just an interface layer to the API wrapper
* I don't have to maintain the API wrapper

and at least one disadvantage
* it's difficult to install the external API wrapper in LibreOffice python

The current version (0.1.0) has brought the API wrapper into the extension which means it is now easy to install. I would like the extension to be able to support many more exchanges and perhaps more information than just prices. There is an excellent JavaScript/Python/PHP library for cryptocurrency trading and e-commerce with support for many bitcoin/ether/altcoin exchange markets and merchant APIs called [ccxt](https://github.com/kroitor/ccxt) which would be the model for the breadth of exchanges to support.
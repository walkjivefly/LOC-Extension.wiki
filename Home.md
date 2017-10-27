# Welcome to the LOC-Extension wiki!

Cryptocurrencies, bitcoin and altcoins are all the rage. Lots of people are discovering them for the first time. After buying their first bitcoin they might get a bit more adventurous and trade some of their bitcoin for the latest must-have altcoin. Then they think it would be a good idea to track their holdings in a spreadsheet. At that point they don't really want to have to manually update the prices in the spreadsheet. That's where the LOC Extension comes in.

It was inspired by SMF Extension which gets stock prices from Yahoo and other sources. The latest version of LOC Extension builds on the original which could only get prices from Poloniex. It does this by embedding a snapshot of the ccxt library and gains access to 90 additional exchanges. 

The very first version (0.0.1) used an external API wrapper. This had some advantages:
* the extension is just an interface layer to the API wrapper
* I don't have to maintain the API wrapper

and at least one disadvantage:
* it's difficult to install the external API wrapper in LibreOffice python

The next version (0.1.0) brought the API wrapper into the extension which made it easy to install.

This version (0.2.0) includes a snapshot of Igor Kroitor's most excellent ccxt library. This means it now supports over 90 exchanges. There are 2 functions: GETPOLONIEX() which is retained for backwards compatibility and CCXT() which is a simple interface to the ccxt library. You are recommended to refer to the ccxt documentation for details of the exchanges supported and the tickers for each exchange. 

ccxt is under VERY active development. LOC-extension currently embeds ccxt version 1.9.262 which is already many releases behind the current version. 
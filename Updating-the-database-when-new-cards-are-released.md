# How is the database updated ?
The database is populated/updated using some Google Sheets that I manualy update when new cards are revealed.
There are 3 different Google Sheets:
* [Enlightened Pitch spreadsheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vR29Sp0PHojzlOIULsrzwrXW9fCFwgFkNIoIEVWIvQPaetZYIXnQbhZ8msHd_PR2JwViA-2BNmK2Y3u/pubhtml) contains all the cards in the game, keywords, types, subtypes, classes, etc.
* [Printings spreadsheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vQ8yCwmw7g7JW5WGzp7m_aPydcy7H6O7q1Pr6w91Dzdy3yP9Y1IxppiQriEBEtT31ZhgMcsdYwD3v1r/pubhtml) contains all the printings for every card in the game
* [Images spreadsheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vRO6KoVLk6zTAUEObeldT2OIsYAG6kQYfqWS4qY4k2Fwh0KFf9s40TSC-g9nAafoEiMDJMp_q1NbuZ5/pubhtml) contains the artists and links to images for every printing of a card in the game

A script is executed on the server to download those sheets and write in the DB with their data.

As said in the [API doc](https://github.com/Kevin-Laipe/enlightened-pitch/wiki/API), it's important to understand the difference between a card and a printing. A card is a just a bunch of stats. A printing is a piece of cardboard that is the concrete "instance" of a card. You could also see a card as a proxied game piece while a printing is a collector's item.

This distinction allows for easier erratas (when the text of a card has to be changed), helps with easier deckbuilding on the app, and still allows users to keep an accurate state of their collection.

# Why doing it this way ?
I asked LSS for their data on cards and they gave me a few spreadsheets. I figured I'd write a script to extract the data, then realised there were a few inconsistencies in the spreadsheets and fixed them in order to extract the data. Then I decided that since I was putting so much effort in those spreadsheets, I might as well use them to directly populate/update the DB. Also, Google Sheets may be modified online by different people (even without any technical knowledge) which is a good thing if some people want to help the project !

However, this means that we have to be very careful when changing the spreadsheets for them to work with the import script. Also, we'll have to have a clear separation between data coming from the spreadsheets and data created by users (accounts, copies, decks...) in the DB.
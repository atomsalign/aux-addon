# aux

aux replaces your auction house window on the 1.12.1 client. It scans every page, sorts the results, remembers prices and shows them in your tooltips. This fork does the same job with less work for your computer.

![Search](https://i.imgur.com/iwrPHIE.png)

## Changes in this fork

Version 1.1.0, faster buying:

- One Alt + left-click on a search result buys it. You no longer select it first.
- Is the page not loaded? aux fetches it and buys the auction when it arrives, at the price you clicked. Click another row to cancel.
- Somebody else was faster? You buy the next one right away. aux used to block purchases for 5 seconds.
- Purchase Summary no longer counts auctions you lost.

Version 1.0.11:

- With one item in your results, double-click a line to see its identical auctions one by one. Double-click again to close it.

Version 1.0.8:

- Less stutter during scans. aux does about half the work per page.
- Lower memory use. A simulated search with 2,000 results dropped from 19 MB to 6.5 MB.
- aux reads an auction tooltip when you hover a row or use a text filter. It used to read and store all of them.
- aux checks your selected auction by price data. It used to read the tooltip ten times per second.
- New pages merge into your results. aux used to sort the full list after every page.

Earlier versions:

- aux remembers which items you are able to auction. Hovering an item costs less.
- aux keeps the Today price for 60 seconds.
- Fixed an error on items with a Today price and no long-term value.

The server sets the pace for each page. A scan takes the same time as before.

See the [changelog](CHANGELOG.md) for the full list.

## What you get

- Search: multi-page scans, saved and favorite searches, filters, autocomplete, grouped results.
- Post: stack sizes, prices based on current auctions, a comparison with the vendor price.
- Auctions and Bids: your listings and bids, with quick cancel, bid and buyout.
- Tooltips: auction value, today's lowest price, vendor and disenchant prices.
- Purchase Summary: what you bought this visit, with totals.

## Prices

- Today is the lowest price per unit seen today.
- Value is the long-term price. aux takes a weighted median of up to 11 days. Recent days count more.
- Prices come from your own scans and from other players through the LFT channel. Turn sharing off with `/aux sharing`.

## Search

Separate filter parts with `/`. Separate searches with `;`.

| Search | What it finds |
|---|---|
| `felcloth/exact/stack/5` | Felcloth in stacks of 5 |
| `recipe/usable/not/libram` | Recipes you are able to use, without librams |
| `armor/cloth/50/intellect/stamina` | Level 50 cloth armor with both stats |

The Filter Builder in the search tab helps you build your own.

## Mouse and keys

| Action | What it does |
|---|---|
| Double-click a row | Open or close it. With several items, you see all auctions of the item. With one item, you see the identical auctions one by one |
| Alt + left-click a search result | Buy it. aux fetches the page first when needed |
| Alt + left-click the selected row in Auctions or Bids | Cancel or buy it |
| Alt + right-click the selected row | Bid or cancel |
| Right-click a row | Search for the item |
| Shift + right-click a search result | Add or remove an item favorite |
| Shift + click a row | Link it in chat |
| Ctrl + click a row | Preview it |
| Left-click a header | Sort |
| Right-click a price header | Switch between price per item and per stack |
| Tab | Accept the autocomplete |

## Commands

| Command | What it does |
|---|---|
| `/aux` | Show your settings |
| `/aux scale <number>` | Window size |
| `/aux theme` | Switch between the Blizzard and modern look |
| `/aux undercut` | Undercut other sellers on or off |
| `/aux ignore owner` | Scan without waiting for seller names |
| `/aux post bid` | List by bid price in Post |
| `/aux post duration 6`, `24` or `72` | Default auction length in hours |
| `/aux post stack` | Remember the stack size per item |
| `/aux show hidden` | Show hidden items in Post |
| `/aux crafting cost` | Crafting cost on or off |
| `/aux sharing` | Price sharing on or off |
| `/aux purchase summary` | Purchase Summary on or off |
| `/aux purchase sidebar` | Dock Purchase Summary beside aux |
| `/aux tooltip value` | Long-term price in tooltips |
| `/aux tooltip daily` | Today's price in tooltips |
| `/aux tooltip merchant buy` or `sell` | Vendor prices in tooltips |
| `/aux tooltip disenchant value` or `distribution` | Disenchant info in tooltips |
| `/aux clear item cache` | Clear the item list used for autocomplete |
| `/aux populate wdb` | Fill the client's item cache |

## Clean up old prices

Price history grows over time. These commands remove prices you no longer need. **Deleted prices do not come back.** They disappear for every character on your account in the same market. Close the game and back up `SavedVariables/aux-addon.lua` first.

| Command | What it does |
|---|---|
| `/aux db stats` | Count your old prices by age |
| `/aux db preview [days]` | Show what a cleanup removes. Deletes nothing. Default is 90 days |
| `/aux db apply` | Delete what the last preview showed, within five minutes |
| `/aux db cancel` | Drop the preview |
| `/aux db auto <days>` | Remove older prices at each login. Off by default |
| `/aux db auto off` | Turn automatic cleanup off |
| `/aux db purge` | Delete all prices for this market, after a confirmation |

## Optional addons

aux works on its own. These add to it:

- [ClassicAPI](https://github.com/brues-code/ClassicAPI): vendor prices, faster bag reads in Post, and an options panel under AddOn Options.
- [AuctionQueryThrottle](https://github.com/brues-code/AuctionQueryThrottle): shorter waits between pages, if the server allows it.
- [DucielPerf](https://octowow.st/git/Hapto/DucielPerf) 1.0.1 or later: faster item indexing at login.
- [ShaguTweaks](https://octowow.st/git/OEVG/ShaguTweaks-ClassicAPI): vendor prices when ClassicAPI is missing.

Use one copy of aux at a time.

## Credits

- [shirsig](https://github.com/shirsig/aux-addon-vanilla) created the original Aux.
- [Otari98 and contributors](https://github.com/Otari98/aux-addon) adapted Aux for 1.12.1 servers. [OldManAlpha and contributors](https://github.com/OldManAlpha/aux-addon) carried the Blizzard-style theme by Oldmana and merged [MarcelineVQ's](https://github.com/MarcelineVQ/aux-addon) Purchase Summary and saved search and posting improvements.
- [Dusk-92](https://octowow.st/git/Dusk/aux-addon-ClassicAPI) maintained the performance-focused ClassicAPI fork. [Hapto](https://octowow.st/git/Hapto/aux-addon-ClassicAPI) maintained the base used for this Gitea fork.
- [prodigeomix](https://github.com/prodigeomix/aux-addon) inspired the purchase sidebar. [lioryx](https://github.com/lioryx/aux-addon) inspired grouped buying, item favorites, and clearing recent searches. [Nelethor](https://github.com/Nelethor/Aux-Revamped) inspired the Post vendor comparison. [jrc13245](https://github.com/jrc13245/aux-addon-improved) provided the reference for the empty-selection guards.

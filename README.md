# 🪙 aux — ClassicAPI

## Changes in this copy

This repository is a copy of the aux ClassicAPI fork hosted on octowow.st (see Credits below).

- Remembers whether each item can be auctioned, so hovering no longer scans a hidden tooltip every time.
- Caches the "Today" price for 60 seconds instead of parsing saved history on every hover.
- Fixes an error on items with a "Today" price but no long-term value yet.
- Reads auction tooltips when you hover a row or use a text filter, not for every auction. Large searches use a third of the memory.
- Checks a selected auction without reading its tooltip ten times per second.
- Merges each new page into the results instead of sorting the whole list again.


[![ClassicAPI Optional](https://img.shields.io/badge/ClassicAPI-Optional-yellow.svg)](https://github.com/brues-code/ClassicAPI)
[![DucielPerf Optional](https://img.shields.io/badge/DucielPerf-Optional-yellow.svg)](https://octowow.st/git/Hapto/DucielPerf)
[![AuctionQueryThrottle Optional](https://img.shields.io/badge/AuctionQueryThrottle-Optional-yellow.svg)](https://github.com/brues-code/AuctionQueryThrottle)
[![ShaguTweaks Optional](https://img.shields.io/badge/ShaguTweaks-Optional-yellow.svg)](https://octowow.st/git/OEVG/ShaguTweaks-ClassicAPI)

A performance-focused fork of **aux** for **World of Warcraft 1.12.1**.

Focused on **stability, compatibility and lower runtime overhead** while keeping the original aux Auction House workflow intact.

## What's in this fork

- [ClassicAPI AddOns menu](#addon-options) for Aux settings and price history.
- Grouped auction results, item favorites, and a button to clear recent searches.
- A scrollable purchase sidebar and a per-stack auction versus vendor comparison in Post.
- Readable coin rows and auction and vendor prices on loot roll tooltips.
- Outline dragging, faster autocomplete, and optional ClassicAPI bag reads in Post.
- [Database maintenance](#database-maintenance) with a cleanup preview and optional price expiration.
- Layout and reliability fixes for Purchase Summary, Search, Post, and vendor tooltips.

See the [full changelog](CHANGELOG.md).

## 🔌 Requirements

- **World of Warcraft 1.12.1**
- Do not load another copy of aux at the same time
- **ClassicAPI** adds cached vendor prices, native bag reads in Post and full item links for Ctrl-click previews.
- **DucielPerf 1.0.1 or later** lets Aux index the items already loaded by the client.
- **AuctionQueryThrottle** can reduce client-side query waits on supported servers.
- **ShaguTweaks** supplies fallback vendor prices when its price table is available.

## 📦 Installation

1. Download or clone the repository.
2. Rename the addon folder to **`aux-addon`**.
3. Copy it to:

```text
World of Warcraft\Interface\AddOns\aux-addon
```

4. Restart the game.

> The folder name must be `aux-addon` so it matches `aux-addon.toc`.

## ✨ Main changes

This fork keeps aux's original behaviour and focuses on targeted low-risk improvements:

- Bounded WDB item-cache scanning to avoid large synchronous warm-cache bursts.
- Merchant bag-value refresh changed from permanent polling to one-shot deferred updates.
- Reduced listener and scheduler bookkeeping overhead.
- Daily Auction House minimum cache to avoid repeated SavedVariables parsing.
- Reduced allocations in historical-value calculations.
- Search, Auctions and Bids validation throttled to **10 Hz** instead of every frame.
- Post-tab heavy UI work only runs when something actually changes.
- Autopricing reuses historical, vendor-charge and disenchant calculations.
- Reduced tooltip scans and temporary table creation.
- Auction-listing rendering stops once all visible rows are filled.
- Selection lookup returns immediately once the selected auction is found.
- LFT price-sharing handler rejects unrelated traffic earlier and reuses cached daily minimums.
- Disenchant tooltip calculations are skipped when both disenchant tooltip options are disabled.

aux keeps the native Auction House query flow and waits for `CanSendAuctionQuery()` before requesting the next page. Optional client-side tools such as **[AuctionQueryThrottle](https://github.com/brues-code/AuctionQueryThrottle)** can reduce the vanilla 5-second client-side query delay on compatible servers. **Server-side rate limits still apply.** Embedded **ChatThrottleLib** remains unchanged for safe LFT price sharing.

## 🏛️ Auction House Features

### Search

- Automatic multi-page scanning
- Saved and favorite searches
- Search-history navigation
- Advanced filters and autocompletion
- Sorting across all scanned pages
- Historical-value percentage sorting
- Unit / stack price switching
- Quick Bid / Buyout
- Real Time mode
- Purchase Summary

### Post

- Automatic stack assembly and posting
- Existing-auction scan
- One-click undercut selection
- Per-item posting settings
- Optional bid-price listing
- Saved stack sizes
- Vendor and disenchant safeguards used by autopricing

### Auctions & Bids

- Dedicated active-auction and bid listings
- Quick Cancel / Bid / Buyout validation
- Grouped auction rows with expand / collapse support

## 📊 Price History

aux stores market information using two separate values:

- **Today** — the lowest unit buyout known for the current day
- **Value** — the long-term historical reference calculated from daily values

The daily minimum can come from your own Auction House scans or from compatible `AuxData` messages received through **LFT** when sharing is enabled.

At daily rollover, the minimum becomes a historical data point. aux keeps up to **11 daily values** and calculates an **age-weighted median** to keep the result stable without allowing repeated same-day scans to dominate the history.

Enable both tooltip values with:

```text
/aux tooltip value
/aux tooltip daily
```

## 🔗 LFT Price Sharing

Price sharing is enabled by default.

Toggle it with:

```text
/aux sharing
```

Messages use the format:

```text
AuxData,<item_key>,<unit_buyout_price>
```

Only a lower daily minimum is stored. Searches of **15 pages or more are not broadcast** to reduce LFT channel traffic.

## 🎨 Themes

aux includes two interface styles:

- **Blizzard** — default Blizzard-like theme
- **Modern** — original-style modern theme

Switch with:

```text
/aux theme
```

### Blizzard-like Theme

![Main Screen](https://i.imgur.com/8HTsH2D.png)
![Search Screen](https://i.imgur.com/iwrPHIE.png)
![Post Screen](https://i.imgur.com/mBVV7cf.png)

## 📝 Commands

| Command | Function |
|---|---|
| `/aux` | Show current settings |
| `/aux db` | Show price age statistics and the [expiration setting](#database-maintenance) |
| `/aux purchase sidebar` | Toggle the scrollable purchase sidebar |
| `/aux scale <factor>` | Change UI scale |
| `/aux undercut` | Toggle automatic undercutting |
| `/aux ignore owner` | Toggle waiting for auction owner names |
| `/aux post bid` | Toggle bid-price listing in Post |
| `/aux post duration 6` | Set 6-hour default duration |
| `/aux post duration 24` | Set 24-hour default duration |
| `/aux post duration 72` | Set 72-hour default duration |
| `/aux post stack` | Toggle saved stack size per item |
| `/aux crafting cost` | Toggle crafting-cost information |
| `/aux sharing` | Toggle LFT price sharing |
| `/aux theme` | Toggle Blizzard / Modern theme |
| `/aux show hidden` | Toggle hidden Post items |
| `/aux purchase summary` | Toggle Purchase Summary |
| `/aux tooltip value` | Toggle historical Value |
| `/aux tooltip daily` | Toggle Today value |
| `/aux tooltip merchant buy` | Toggle vendor-buy value |
| `/aux tooltip merchant sell` | Toggle vendor-sell value |
| `/aux tooltip disenchant value` | Toggle disenchant value |
| `/aux tooltip disenchant distribution` | Toggle disenchant distribution |
| `/aux clear item cache` | Clear aux item cache |
| `/aux populate wdb` | Populate local item cache |

## 🖱️ Useful Shortcuts

- **Double-click** a grouped auction row to expand / collapse it
- **Alt + Left-Click** selected row for Buyout / Cancel
- **Alt + Right-Click** selected row for Bid / Cancel
- **Right-Click** a row to search for that item
- **Ctrl + Click** a row to preview supported items
- **Shift + Click** a row to copy its link to chat
- **Left-Click** a header to sort
- **Right-Click** a price header to switch unit / stack pricing
- **Tab** accepts search autocompletion

## 🔎 Search Filters

Queries are separated by `;`, while individual filter parts use `/`.

Examples:

```text
felcloth/exact/stack/5
recipe/usable/not/libram
armor/cloth/50/intellect/stamina
```

The built-in **Filter Builder** can be used as a visual tutorial for more advanced filters and logical operators.

## ⚙️ Compatibility

- World of Warcraft 1.12.1
- Custom Auction House behaviour used by some 1.12.1 servers
- Custom-item cache / autocompletion support
- Optional ShaguTweaks vendor-value fallback
- Optional AuctionQueryThrottle support for faster client-side paging on compatible servers
- Existing aux SavedVariables format preserved
- Existing LFT `AuxData` message format preserved

## ⚠️ Notes

- aux follows the normal `CanSendAuctionQuery()` flow. AuctionQueryThrottle can remove the vanilla client-side 5-second floor on compatible servers, but **server-side throttles still apply**.
- `Today` is the **lowest price seen today**, not simply the most recently scanned listing.
- Server deposit costs can differ from the locally displayed estimate.
- ChatThrottleLib is kept intact for safe chat-rate handling.

## 📸 Additional Screenshots

### Search Results

![Search Results](http://i.imgur.com/hI6ODqM.png)

### Saved Searches

![Saved Searches](http://i.imgur.com/dICDnxR.png)

### Filter Builder

![Filter Builder](http://i.imgur.com/8hilZc9.png)

## 🙏 Credits

- [shirsig](https://github.com/shirsig/aux-addon-vanilla) created the original Aux.
- [Otari98 and contributors](https://github.com/Otari98/aux-addon) adapted Aux for 1.12.1 servers. [OldManAlpha and contributors](https://github.com/OldManAlpha/aux-addon) carried the Blizzard-style theme by Oldmana and merged [MarcelineVQ’s](https://github.com/MarcelineVQ/aux-addon) Purchase Summary and saved search and posting improvements.
- [Dusk-92](https://octowow.st/git/Dusk/aux-addon-ClassicAPI) maintained the performance-focused ClassicAPI fork. [Hapto](https://octowow.st/git/Hapto/aux-addon-ClassicAPI) maintained the base used for this Gitea fork.
- [prodigeomix](https://github.com/prodigeomix/aux-addon) inspired the purchase sidebar. [lioryx](https://github.com/lioryx/aux-addon) inspired grouped buying, item favorites, and clearing recent searches. [Nelethor](https://github.com/Nelethor/Aux-Revamped) inspired the Post vendor comparison. [jrc13245](https://github.com/jrc13245/aux-addon-improved) provided the reference for the empty-selection guards.

## AddOn options

With ClassicAPI, open **Escape → AddOn Options → AddOns → Aux**. Apply or close
to save changes to tooltip prices, search grouping, purchases, posting, sharing,
scale and theme. Reload the UI for settings marked with an asterisk.

Expand **Aux → Price History** for statistics, a cleanup preview, automatic
expiration and **Delete history...**. History actions run separately from the
main settings. Enabling expiration saves the chosen number of days immediately.
Cleanup previews appear in chat.

## Database maintenance

Start with `/aux db preview`. It scans up to 100 records per frame without
deleting anything. Back up the account's SavedVariables/aux-addon.lua with
the game closed before applying cleanup or enabling expiration.

| Command | Effect |
| --- | --- |
| `/aux db stats` | Show cumulative counts older than 30, 60, 90 and 180 days for this market. |
| `/aux db preview [days]` | Preview stale prices and duplicate item data. Defaults to 90 days. Estimated savings count text bytes only. |
| `/aux db apply` | Delete unchanged candidates from the last preview within five minutes. |
| `/aux db cancel` | Discard the pending preview. |
| `/aux db purge` | Open a confirmation dialog to delete all price history for the current market, including today's lows. |
| `/aux db auto 90` | Starting next login, expire history older than 90 days in this market. Choose 1 to 3650 whole days. |
| `/aux db auto` or `/aux db auto off` | Check the setting or disable expiration. It starts disabled. |

**Deleting history cannot be undone.** It affects every character on this
account sharing the market shown in the confirmation dialog. On Nordanaar
this includes both factions. Other markets, vendor data, saved searches,
favorites and settings stay intact. New scans and LFT sharing can add prices again.

Age uses the newest recorded price day, including a pending daily minimum.
The timestamp marks the end of the observation day. Reading a tooltip does
not refresh an old price. Records without a usable date are kept. Expiration
removes the entire stale item price record. It never trims an active item's
older samples. Characters sharing this market share the change.

Automatic expiration skips item cleanup. Manual previews check the account-wide
item cache for duplicate metadata when another stored ID owns the name and
ClassicAPI confirms the client can supply the duplicate. Items have no last-use
date. Unique items, autocomplete, favorites, vendor prices and searches stay intact.
A preview of zero duplicates is normal.

## Memory and storage

Closing the auction house clears live listings and paused scan positions.
Search filters, favorites, purchase summaries and price history remain available.
Run the search again to get current listings.

The first login after using experimental storage in a test build restores standard item paths and
history timestamps for all saved markets. Log out normally to save the conversion.

If the login index is empty, Aux retries once when a cache API is available.
Items saved on previous visits remain available for exact searches.

## Optional purchase sidebar and buying tools

- Purchase Summary follows the latest buy at the bottom of the list. Repeat
  purchases move the existing row down and update its totals. Use the mouse
  wheel to review earlier purchases until you close the auction house.
- Use `/aux purchase sidebar` to prefer docking beside Aux. If space above
  the window is tight, the summary uses available space beside or below it.
- In Search Results, turn on **Grouped** to summarize matching auctions by
  item and suffix. Hover a summary for units and the lowest unit buyout.
  Double-click it to see the individual auctions and select a listing to buy.
- Shift-right-click a Search Results row to toggle its item favorite.
  Open **Saved Searches → Item Favs** to browse them. Left-click runs
  a manual exact search. Right-click removes the favorite.
- **Clear Log** clears recent queries. Saved filters and favorite
  items stay available.
- Post shows the configured buyout, vendor proceeds, and the difference for
  one stack before auction fees. The comparison is for ordinary stacks.

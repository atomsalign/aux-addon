# Changelog

## [1.1.2] - 2026-12-25

- Remove the optional addons list from the README. No changes to the addon itself.

## [1.1.1] - 2026-12-24

- Shorten the README. No changes to the addon itself.

## [1.1.0] - 2026-12-24

- Alt-left-click buys a search result in one click when its page is loaded.
- When the page is not loaded, Alt-left-click fetches it and buys the auction once it arrives. Item, stack, bid, buyout and time left must still match. Selecting another row, a failed search or closing the auction house cancels it.
- Release the purchase lock as soon as the server reports a lost auction, instead of after 5 seconds. Lost auctions no longer appear in Purchase Summary.
- Ignore a second Alt-left-click for 0.6 seconds after a purchase, so it does not buy the auction that moves under the cursor.

## [1.0.11] - 2026-12-24

- With a single item in the results, double-clicking opens the clicked line and shows its identical auctions one by one. It no longer collapses the whole list.
- Clicking an auction in an opened line selects that auction only.

## [1.0.10] - 2026-12-24

- Double-clicking collapses and expands the auctions when the results contain a single item. The tooltip offered this, but nothing happened.

## [1.0.9] - 2026-12-24

- Rewrite the README. No changes to the addon itself.

## [1.0.8] - 2026-12-24

- Read auction tooltips on demand. Scans no longer read and store one for every auction. Text filters and charged items still read theirs from the auction.
- Check whether a selected auction is still in place from its price data alone.
- Compare auctions once instead of twice when searching for a selected one.
- Merge each scanned page into the sorted results. Set column widths only when they change.
- Reduce string comparisons when sorting and temporary tables when reading items and tooltips.

## [1.0.7] - 2026-12-13

- Give Purchase Summary more vertical space and scroll to the latest purchase. Repeat buys move the existing row to the bottom and update its totals.

## [1.0.6] - 2026-12-13

- Add Aux and Price History panels to the ClassicAPI AddOns menu. Controls load on first use.
- Add a confirmation dialog for deleting the current market's price records, including daily lows. Open it from Price History or with `/aux db purge`.

## [1.0.5] - 2026-12-12

- Release temporary Search, Bids and Auctions listings when the auction house closes. Keep search filters, favorites and price history.
- Add `/aux db` commands for price age statistics, cleanup previews and optional expiration by market. Automatic expiration is off by default.
- Reduce scan allocations and redundant tooltip reads. Keep recording prices beyond the 2,000-row display limit and skip sorting unchanged results.
- Use DucielPerf 1.0.1's cached item list when available. Keep the bounded fallback and retry an empty index once after login.
- Speed up autocomplete and saved item lookups. Keep offline item data and skip sorting already ordered suggestions.
- Prevent detached price icons from covering recipe descriptions when a tooltip rebuilds on first hover.
- Remove cross-account file synchronization and the temporary profiling tools. Existing price history and LFT sharing remain available.
- Restore standard item paths and price timestamps for accounts that tried experimental storage.

## [1.0.4] - 2026-11-21

### Hotfixes - 2026-11-22

- Extend price tooltips to both sides of trades, plus outgoing mail and buyback on clients with the corresponding item-link APIs.
- Show stack totals for Vendor and Aux prices when Shift is held over items in the main bank slots.

### Initial release

- Show Aux auction estimates and vendor sell prices in loot roll item tooltips using the existing tooltip settings.

## [1.0.3] - 2026-11-09
- Skip the ShaguTweaks vendor-price fallback when its price table or item price is unavailable.
- Compact the Saved Searches footer buttons to clear the gold display.
- Add a scrollable Purchase Summary sidebar, grouped buying, item favorites, Clear Recent Searches, and the per-stack vendor comparison in Post.
- Guard Post settings and saved bid/buyout selections when there is no selected item.
- Add on-demand profiling for auction tooltip reads, record and display sorting, and Post bag rebuilds, with optional ClassicAPI memory snapshots.
- Reuse a ClassicAPI bag slot buffer in Post and keep the legacy reads for incomplete slot data and clients without the API. Posting eligibility and charge checks still use the existing tooltip path.
- Verified that Aux's Ctrl-click already uses the dressing-room entry point enhanced by ClassicAPI.

## [1.0.2] - 2026-11-06
- Purchase Summary rows grow to fit wrapped item names and count/price text.
- Retains the prior local tooltip, ClassicAPI vendor price, outline-drag and dark-background changes.

## [1.0.1] - 2026-09-06

Tooltip readability update preserving the existing aux pricing model and Auction House workflow.

### Tooltips

- Replaced colored decimal-style AUX money strings with Blizzard gold, silver and copper coin icons.
- Money values now use white tooltip text and right-aligned Auctionator-style positioning.
- Renamed the visible `Value:` tooltip label to `Auction:` while keeping the existing internal `settings.value` and historical pricing logic unchanged.
- Added dynamic tooltip width handling for large prices and reset the minimum width when the tooltip closes.
- Preserved integer copper display for fractional internal disenchant expectations.

### Compatibility & validation

- No changes to SavedVariables, price history, LFT `AuxData` sharing, Auction House throttling or posting behaviour.
- No new `OnUpdate` handler or permanent polling was introduced.
- Validated in-game on WoW 1.12.1, including different price sizes and native tooltip money display.

## [1.0.0] - 2026-09-05

First formal release of the performance-focused `aux-addon-ClassicAPI` fork for World of Warcraft 1.12.1.

### Performance

- Reworked listener bookkeeping to avoid repeated full listener scans and unregister unused events earlier.
- Thread scheduler now stops its `OnUpdate` handler when no live work remains.
- Bounded WDB item-cache scanning to avoid large synchronous warm-cache bursts.
- Replaced permanent merchant polling with one-shot deferred inventory refreshes.
- Added a daily-minimum price cache to avoid repeated SavedVariables history parsing.
- Reduced temporary allocations in historical-value calculations while preserving the existing weighted-median behaviour.
- Throttled Search, Auctions and Bids selection validation to 10 Hz instead of every frame.
- Post-tab heavy UI work now runs only when its state actually changes.
- Autopricing reuses historical-value, charge and disenchant calculations instead of repeating them.
- Reduced tooltip string work and temporary table creation.
- Auction listing rendering stops once all visible rows are filled.
- Selection lookup returns immediately after the selected auction is found.
- LFT price-sharing handling rejects unrelated traffic earlier and reuses cached daily minimums.
- Disenchant tooltip calculations are skipped when both disenchant tooltip options are disabled.

### History & LFT sharing

- Preserved the existing daily-minimum history format and SavedVariables schema.
- `Today` remains the lowest known unit buyout for the current day.
- `Value` remains the long-term historical reference based on up to 11 daily values and an age-weighted median.
- Compatible `AuxData,<item_key>,<unit_buyout_price>` messages received through LFT can update the current daily minimum.
- Searches of 15 pages or more are not broadcast through LFT to reduce channel traffic.
- Embedded ChatThrottleLib behaviour is intentionally unchanged.

### Auction House behaviour

- Auction House server request throttling and query delays are intentionally unchanged.
- Bid, Buyout and Cancel actions retain synchronous validation before execution.
- Existing posting formulas, undercut rules and pricing thresholds are preserved.
- Existing auction grouping, sorting and expand/collapse behaviour is preserved.

### Tooltips & item handling

- Preserved normal tooltip text, colors, requirements and durability checks.
- Durability scanning is only performed where strict auctionability checks require it.
- Optional disenchant value and distribution output remains unchanged when enabled.

### Documentation

- Reworked the README in a compact ShaguTweaks-style format.
- Added documentation for `Value` vs `Today`, LFT price sharing, commands, shortcuts and performance changes.
- Corrected documented posting durations to 6 / 24 / 72 hours.
- Clarified that the repository currently has no hard ClassicAPI dependency and that ShaguTweaks remains optional.

### Validation

The performance changes were tested incrementally in-game on WoW 1.12.1, including Auction House search, Real Time mode, Bid, Buyout, Cancel, Post, merchant updates, tooltips, history and LFT sharing paths.

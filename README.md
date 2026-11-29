# Forever Listing Log

An auction house helper for WoW Forever. It tells you what to buy, what to sell and at what price, keeps a record of
your trades, and counts what all your characters hold.

## Get it

**[Download Install-ForeverListingLog.cmd](https://github.com/iainkek/forever-listing-log/releases/download/current/Install-ForeverListingLog.cmd)**
and double-click it (Windows 10 or 11). It installs the addon and keeps it up to date; the steps are under "the
installer" below. Or take [ForeverListingLog.zip](https://github.com/iainkek/forever-listing-log/releases/download/current/ForeverListingLog.zip)
and unzip it into `AddOns` yourself.

The price files that come with it are made from scans of the **US PvP Alliance** auction house. On another realm group
or faction the addon says so and leaves them out; everything that works from your own scans still works.

## Install

1. Close the game.
2. Unzip the file you were given into `World of Warcraft\_forever_\Interface\AddOns`. You should end up with a folder
   called `ForeverListingLog` there, with the `.toc` file directly inside it.
3. Install **Auctionator** and **Syndicator** (Syndicator comes with Baganator) if you don't have them. The addon runs
   without them, but Auctionator does the searching and buying, and Syndicator is how it knows what you hold.
4. Start the game. `/fll` opens the window; so does the coin on the minimap.

### Or: the installer, which also keeps it up to date

If you were given a link to **Install-ForeverListingLog.cmd** instead of a zip:

1. Download it and double-click it. Windows may say it "protected your PC" because the file is from the internet:
   choose **More info**, then **Run anyway**. (It is a text file: right-click, Edit, to read what it does first.)
2. It finds the game (or asks for your World of Warcraft folder), downloads the addon with its price files into
   `AddOns\ForeverListingLog`, and sets a Windows task, "Forever Listing Log update", that looks for a newer copy
   every hour.
3. That's all. The game reads a newer copy when you log in or type `/reload`.

It downloads one zip of addon files (Lua text, no programs) and nothing else. To stop the updates, run
`schtasks /delete /tn "Forever Listing Log update" /f` in a Command Prompt; to remove the addon, delete its folder.

## Using it

The first time you open the window it shows a one-page guide. The **?** on the title bar brings it back.

- At the auction house press **Full scan** (one every 15 minutes). Everything else is judged on your last scan.
- **To do** is the list to work down: what to buy now, what to sell, what to relist.
- The **box at the top** finds any item by part of its name and says what to do with it. `/fll find copper` does the
  same from chat.
- Every item's tooltip gets a line: sell on the auction house, vendor it, or a buy at a price.
- **Stock** is everything your characters hold with its price; **Trades** is what you bought and sold, read from your
  mail, with the profit on each sale.
- `/fll help` lists the chat commands.

## The price files (the "market pack")

Four files in the addon's folder hold the market's side of it: `BuyList.lua`, `Advice.lua`, `History.lua` and
`Status.lua`. They are made from one player's scans of **one auction house and faction**, and they go stale: buy lines
and price history a few days old are still useful, a few weeks old are not.

- If your zip was called `...-with-market-...`, they are already in it.
- Installed with the installer (above), they keep themselves up to date.
- From a zip, to bring them up to date, unzip a newer `market-pack-<date>.zip` over the same `AddOns` folder (say yes to replacing
  the four files), then `/reload` in game.
- On a realm or faction the pack wasn't made for, the addon says so in chat and leaves the pack out: its prices would
  be another market's. Everything below still works.

## What works with and without the pack

| | Addon alone | With a market pack |
|---|---|---|
| Full scans, underpriced listings, vendor flips | yes | yes |
| Stock across your characters, with prices from your scans | yes | yes |
| Trade log and profit, from your mail | yes | yes |
| Tooltip line: auction house against vendor | yes | yes |
| Search | what you hold and the game has shown you | every priced item |
| Buy list with buy-under prices and reasons | no | yes |
| Price history and charts | from your own scans on | from launch |
| High-end mats, item links, turn-ins, levelling curve, other faction's prices | no | yes |
| Your own crafts, plans worth buying and profession routes | no | no |

The last row is worked out from one account's skills, recipes and stock, so nobody else's pack can hold it. It needs
the companion program run against your own game folder; ask whoever gave you this.

## Nothing leaves your computer

The addon reads the auction house and your mail and saves what it finds in its own saved-variables file. It sends
nothing anywhere.

## Credits

The buy queue's purchase calls follow ForeverWowCraft Scanner's shopping list (MIT): see NOTICE.

# European Electricity Monitor

![European Electricity Monitor map: bidding zones of Europe coloured from cheap to expensive with the average day-ahead price of each](assets/european-electricity-monitor-map-desktop.png)

Live: [logicencoder.com/european-electricity-monitor](https://logicencoder.com/european-electricity-monitor/)

I was trying out how to build a wrapper around publicly available data, and the electricity market of Europe was one of the two I made. The other one is [Air Quality Slovakia](https://github.com/logicencoder/air-quality-slovakia-bridge-overview).

European Electricity Monitor is a public web page with hourly day-ahead prices, demand, generation by fuel, cross-border flows, installed capacity and imbalance prices, for 42 bidding zones. A Python program collects the data from the ENTSO-E Transparency Platform, where Europe's grid operators publish it, and a WordPress plugin draws the map, the charts and the tables. Look here when you want to know when electricity is cheapest, how countries compare, or what demand and generation looked like when a price jumped.

## Tech stack

| Layer | Technologies |
|---|---|
| Core stack | Python; PHP; WordPress; JavaScript; SQLite |

## Price map

Is electricity cheaper next door today? The map answers that before you read a single number. Blue zones are cheap, orange ones are expensive, and the price is written in each of them. Switch between today and tomorrow, take the daily average or go hour by hour, and watch how the expensive evening moves across Europe. Some countries, like Norway, Sweden and Italy, are split into several zones, and their borders are drawn approximately.

If you don't want a map, the same data are there as tiles, with the averages of the regions and a table of all markets next to it. A zone that publishes nothing stays grey.

## European markets

![European Electricity Monitor overview: European average price, hourly price, markets ranked by daily average and the biggest moves](assets/european-electricity-monitor-desktop.png)

The Overview has all the zones together: the average price in Europe, how it changed against the previous day, the cheapest and the most expensive market, and where the cheapest three hours start. This is the page to open first in the morning.

## Prices of one market

![European Electricity Monitor prices: markets compared, recent days and a heatmap of days and hours](assets/european-electricity-monitor-prices-desktop.png)

Choose your country and you get its day hour by hour, with the cheapest three-hour block marked, which is handy when you decide when to run something that eats a lot of power. The market has a price for every 15 minutes, and those are here too. Tomorrow's prices appear after the market publishes them, around 13:00 CET.

Up to four markets can be drawn over each other. The heatmap puts days and hours together, so a cheap night or an expensive evening is visible at once, and the history goes from the last week up to a year, as far as the data are stored.

## Statistics

![European Electricity Monitor statistics: daily average price with its range, average day, cheapest and most expensive markets and months compared](assets/european-electricity-monitor-statistics-desktop.png)

One expensive day doesn't mean an expensive country. The statistics are calculated from the stored data, for the last 30 days, for one month or for everything: the average price, the lowest and the highest hour, how many hours were below zero, and how big the difference is between the cheap and the expensive part of a day.

You also see what an average day looks like, how much of the generation was renewable, which markets are the cheapest and which the most expensive, and the months next to each other. Days that are not complete are left out.

## Power system

![European Electricity Monitor power system: generation by fuel against consumption, net export, price, and comparisons of wind and sun, borders and countries](assets/european-electricity-monitor-power-system-desktop.png)

A price alone doesn't say what was going on in the grid. Choose a country and one day, a week or a month, and you read how much it generated, how much it used and which fuel made most of it. Under the generation there is the export or import with the neighbours, with the names of the countries that are counted, and the price of the same hours, so you can look at all of it together.

Then there are three comparisons across Europe:

- **Wind and sun:** the same hours of the day on calm days and on windy and sunny ones, and how different the price was.
- **Borders:** where the price jumps the most between two neighbours, which side is the cheaper one, and how often both pay the same.
- **Countries:** what each one runs on, and how much of it is nuclear, hydro, wind and sun.

If you want more detail, load and generation, flows and imbalance have their own tabs. The consumption is there next to the forecast, with how far off the forecast was.

![European Electricity Monitor imbalance: imbalance price against the day-ahead price hour by hour, regulation volumes and the largest gaps](assets/european-electricity-monitor-imbalance-desktop.png)

Imbalance is about how much the grid operator had to add or take away to keep the system stable. It has a price of its own, and next to the day-ahead price you see in which hours the two went far apart. Only some areas publish it, and with a delay. Where a zone publishes nothing, you read that, and the gap is not filled with a guess.

## Settings and data age

You can change the colours of the prices, the style of the map, dark or light theme, and €/MWh for cents per kWh, which is closer to what people know from a bill. Your favourite markets are remembered. The time of the last update is always on the page, and About data lists each dataset with its source, how much of it is there and how it is calculated.

Explore [European Electricity Monitor](https://logicencoder.com/european-electricity-monitor/).

---

Private code: [elec-prices-bridge](https://github.com/logicencoder/elec-prices-bridge)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)


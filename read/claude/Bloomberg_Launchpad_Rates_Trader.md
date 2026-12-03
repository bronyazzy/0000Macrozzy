# Bloomberg Launchpad Blueprint for an Interest Rate Trader

**What this is:** a build guide for your Launchpad. It covers which Bloomberg pages (functions) to focus on, why each one matters, what to put on each screen, and a daily routine.
**Base case:** G10 rates with USD as the anchor (cash govts, bond futures, SOFR/OIS swaps, STIR, options). If you trade another market, keep the structure and change the tickers (see "Your home market" in section 3).
**Times:** shown in Manila time (UTC+8, no daylight saving).
**Prepared:** December 2026.

> Function codes were checked against Bloomberg's own cheat sheets and Launchpad guides (see References). Bloomberg sometimes renames functions. If a code or ticker does not load on your terminal, press `<HELP>`, type a keyword and use autocomplete, or use `SECF <GO>` (Security Finder).

---

## 0. The logic behind the layout

Every day a rates trader has to answer five questions. Each screen answers some of them.

| Question | Pages that answer it | Screen |
|---|---|---|
| 1. What is priced? | `WIRP`, `FWCM`, curves, swap monitors | 1 and 3 |
| 2. What can change it today? | `ECO`, central bank pages, news, auctions | 2 |
| 3. How is the market moving? | Launchpad monitors, `GC`, CIX spreads, `GIP` | 1 and 3 |
| 4. Where are the flows and positions? | `IB`, `FIT`, `ALLQ`, `SDR`, `COT` | 4 |
| 5. What is my risk? | `SWPM`, `DLV`, `VCUB`, `MARS` | 3 and 4 |

---

## 1. The 12 pages to master first

If you only learn 12 functions, learn these.

| # | Function | What it shows | Why it matters to a rates trader |
|---|---|---|---|
| 1 | `WIRP <GO>` | Market-implied policy path: probability and bp of hikes or cuts at each central bank meeting (Fed, ECB, BoE, BoJ, RBA and more) | The front end trades against this pricing. Every data print or central bank speech changes it. A trade idea is basically "the market prices X, I think Y". |
| 2 | `ECO <GO>` | Economic calendar: time, consensus, prior, actual, surprise | Tells you **when** volatility will hit. Yields move on the surprise vs consensus, not on the number itself. |
| 3 | `BTMM <GO>` | One-page snapshot for one country: policy rate, overnight and repo, bills, coupons, futures, swaps | The fastest "where are we" check every morning. Change the country for EUR, GBP, JPY. |
| 4 | `WB <GO>` | World government bond yields and changes | Shows if a move is **global** (all curves) or **local** (one country). That decides whether you follow it or fade it. |
| 5 | `GC <GO>` | Graph curves. Compare today vs 1D / 1W / 1M, govt vs swap curves | See bull or bear, steepening or flattening, at a glance. You can type the curves you want in plain words. |
| 6 | `FWCM <GO>` | Forward curve matrix (1y1y, 2y1y, 5y5y and so on) | Forwards show what policy path and term premium are priced. They are also the base for carry and roll-down. |
| 7 | `SWPM <GO>` | Swap Manager: price and risk any swap, OIS, basis swap or swaption | DV01, carry and roll, scenario P&L. Check fair value before you trade or quote. |
| 8 | `USSW` / `IRSB` / `WS <GO>` | Swap monitors: US swaps; swap rates by currency; world swap matrix | Swap curve levels and swap spreads in one place. |
| 9 | `VCUB <GO>` | Swaption volatility cube (expiry x tenor x strike) | The price of optionality and how big a move the market expects. Vol often moves before outright rates in a risk-off. |
| 10 | `DLV <GO>` | Bond futures deliverable basket: CTD, implied repo, basis | Futures trade off the cheapest-to-deliver bond. You need this for hedge ratios, basis trades and rolls. |
| 11 | `CIX <GO>` + `GIP` / `G` | Custom spread tickers, plus intraday and custom charts | Turns 2s10s, flies and swap spreads into live tickers you can monitor, chart and alert on. |
| 12 | `FIRS` / `TOP BON` / `NLRT <GO>` | First Word headlines, top bond news, news alerts | Headlines move rates in seconds. Filter them to what matters for your book. |

---

## 2. Screen layout

A Launchpad **view** is one saved layout across all your screens. Build **one main view** (below) that you use every day, plus a few small **event views** for special days (section 10).

```
+---------------------------------+---------------------------------+
| SCREEN 1  MARKET MONITOR        | SCREEN 2  POLICY, DATA, NEWS    |
|                                 |                                 |
| [A] Govt yields 2/5/10/30       | WIRP  Fed / ECB / BoE / BoJ     |
| [B] Curves, flies, spreads      | ECO   today + this week         |
| [C] Bond futures                | News: FIRS (First Word)         |
| [D] Front end & funding         | News: TOP BON + your filters    |
| [E] Swaps, OIS, inflation       | FED / ECB / BOJ / CENB pages    |
| [F] Vol & cross-asset           | Auction calendar / results      |
| GIP: TY1 + your key spread      |                                 |
+---------------------------------+---------------------------------+
| SCREEN 3  CURVE / RV / VOL      | SCREEN 4  EXECUTION & COMMS     |
|                                 |                                 |
| GC    curves vs 1D/1W/1M        | IB    brokers & dealers         |
| FWCM  forwards & carry          | FIT / ALLQ / TSOX               |
| SWPM  pricing & risk            | DLV / CTM / EXS (futures)       |
| VCUB  swaption vol              | SDR prints / COT positioning    |
| G / HS  RV history charts       | ALRT  alert manager             |
+---------------------------------+---------------------------------+
```

- **2 screens:** merge Screen 1 with Screen 3, and Screen 2 with Screen 4.
- **6 screens:** give vol (`VCUB`, `OMON`, `MOVE`) and futures (`DLV`, `CTM`, `EXS`) their own screens.
- Put the market monitor where your eyes rest most, usually straight ahead.

Priority marks used below: ★★★ keep open all day, ★★ check several times a day, ★ weekly or when needed.

---

## 3. Screen 1 – Market monitor

Build six Launchpad monitors (A to F). Suggested columns: **Last, Net Chg, High, Low, Chg 1W, Chg 1M, Time** (a monitor can hold up to 14 columns). For futures, add **Volume** and **Open Interest**.

> Generic yields are quoted in %. A net change of -0.052 means -5.2 bp. Build spreads with CIX and multiply by 100 so they show in bp (section 7).

### Monitor A – Government yields (generic benchmarks)

| Country | 2Y | 5Y | 10Y | 30Y |
|---|---|---|---|---|
| US | `USGG2YR Index` | `USGG5YR Index` | `USGG10YR Index` | `USGG30YR Index` |
| Germany | `GDBR2 Index` | `GDBR5 Index` | `GDBR10 Index` | `GDBR30 Index` |
| UK | `GUKG2 Index` | `GUKG5 Index` | `GUKG10 Index` | `GUKG30 Index` |
| Japan | `GJGB2 Index` | `GJGB5 Index` | `GJGB10 Index` | `GJGB30 Index` |

Add as needed: US 3M bill `USGG3M Index`, Italy 10Y `GBTPGR10 Index`, France 10Y `GFRN10 Index`, Australia 10Y `GACGB10 Index`, Canada 10Y `GCAN10YR Index`, China 10Y `GCNY10YR Index`.

**Why:** these are your core levels. Watch which tenor leads. The 2Y is mostly policy expectations, the 10Y is growth plus term premium, and the 30Y is supply, term premium and pension or insurance demand.

### Monitor B – Curves, flies and spreads (your CIX tickers, in bp)

| Name | Formula to build in CIX | Why |
|---|---|---|
| US 2s10s | `(USGG10YR Index - USGG2YR Index)*100` | Policy vs growth. A bull steepener usually means the market is pricing cuts. |
| US 5s30s | `(USGG30YR Index - USGG5YR Index)*100` | Long-end term premium and supply. |
| US 2s5s10s fly | `(2*USGG5YR Index - USGG2YR Index - USGG10YR Index)*100` | Is the belly rich or cheap vs the wings? Here, + means belly cheap. |
| US 10Y swap spread | `(USOSFR10 Curncy - USGG10YR Index)*100` | Dealer balance sheet, Treasury supply, funding. |
| UST vs Bund 10Y | `(USGG10YR Index - GDBR10 Index)*100` | US vs Europe growth and policy. |
| BTP vs Bund 10Y | `(GBTPGR10 Index - GDBR10 Index)*100` | Euro-area risk and fragmentation. |
| Bund 2s10s | `(GDBR10 Index - GDBR2 Index)*100` | EUR curve and the ECB path. |
| JGB 10s30s | `(GJGB30 Index - GJGB10 Index)*100` | BoJ policy and demand for long JGBs. |

### Monitor C – Bond futures

| Market | Tickers |
|---|---|
| US | `TU1` (2Y), `FV1` (5Y), `TY1` (10Y), `UXY1` (Ultra 10Y), `US1` (Bond), `WN1` (Ultra Bond), all `Comdty` |
| Euro | `DU1` (Schatz), `OE1` (Bobl), `RX1` (Bund), `UB1` (Buxl), `IK1` (BTP), `OAT1` (OAT), all `Comdty` |
| Others | `G 1 Comdty` (Long Gilt), `JB1 Comdty` (JGB), `YM1` / `XM1 Comdty` (Australia 3Y / 10Y), `CN1 Comdty` (Canada 10Y) |

**Why:** futures are the most liquid hedge. During your Asia morning they are often the cleanest way to see and trade what happened in the US and Europe. Volume spikes show where the flow is.

### Monitor D – Front end and funding

| Group | Tickers | Why |
|---|---|---|
| Policy rates | `FDTR Index` (Fed funds target, upper bound), `EUORDEPO Index` (ECB deposit rate), `UKBRBASE Index` (BoE Bank Rate) | The anchor for the whole curve. For other central banks, find the ticker in `CENB <GO>`. |
| Overnight rates | `SOFRRATE Index` (SOFR), `FEDL01 Index` (effective fed funds), `ESTRON Index` (€STR), `SONIO/N Index` (SONIA), `MUTKCALM Index` (TONA) | SOFR trading above fed funds, especially at month end or quarter end, signals tighter repo funding. |
| STIR futures | `SFR1` to `SFR8 Comdty` (3M SOFR strip), `FF1` to `FF3 Comdty` (fed funds futures), `ER1` to `ER4 Comdty` (3M Euribor) | Where a policy repricing shows first, contract by contract. |

### Monitor E – Swaps, OIS and inflation

| Group | Tickers |
|---|---|
| USD SOFR OIS | `USOSFR2`, `USOSFR5`, `USOSFR10`, `USOSFR30 Curncy` |
| EUR | `EESWE2`, `EESWE10 Curncy` (€STR OIS), `EUSA10 Curncy` (vs 6M Euribor) |
| GBP | `BPSWS2`, `BPSWS10 Curncy` (SONIA OIS) |
| US inflation | `USGGBE10 Index` (10Y breakeven), `USSWIT10 Curncy` (10Y CPI swap), `USGGT10Y Index` (10Y TIPS real yield) |

**Why:** swaps are where hedgers and issuers trade, and the overnight-rate (OIS) curves are now the market's discount curves. USD LIBOR ended in June 2023, so ignore old LIBOR swap tickers. If a swap ticker does not load, open `USSW <GO>` or `IRSB <GO>`, click the rate you want and read its ticker.

### Monitor F – Volatility and cross-asset

`MOVE Index` (US Treasury implied vol), `VIX Index`, `DXY Curncy`, `EURUSD Curncy`, `USDJPY Curncy`, `SPX Index`, `CL1 Comdty` (WTI), `CO1 Comdty` (Brent), `XAU Curncy` (gold).

**Why:** rates rarely move alone. Oil feeds breakevens, an equity sell-off usually brings a bond rally, USDJPY moves with JGB and BoJ expectations, and a jump in MOVE is a warning to cut size.

### Charts on Screen 1

Two `GIP` (intraday) charts: one for `TY1 Comdty` (or `USGG10YR Index`) and one for your main CIX spread. Use `SGIP` for a live intraday spread between two securities.

### Your home market

Add a seventh monitor for the market you trade most. Use `CRVF <GO>` and search your country (for example "Philippines") to find the government and swap curves, `WB <GO>` for generic yields, and `CENB <GO>` for the policy rate. Add the FX rate too (for example `USDPHP Curncy`).

---

## 4. Screen 2 – Central banks, data and news

| Priority | Function | Use it for | Why it matters |
|---|---|---|---|
| ★★★ | `WIRP <GO>` | Implied rate and probability for each meeting. Switch between central banks. | Check it before and after every big data print and speech. The change in pricing shows how the market reacts. |
| ★★★ | `ECO <GO>` | Today's and this week's releases. Filter to US, euro area, UK, Japan, Australia, China, high relevance only. Show consensus, actual, prior and **surprise** columns. | Know the clock. Never be caught by a scheduled number. |
| ★★★ | News panel: `FIRS` | Bloomberg First Word, the fastest market headlines | The first headline is what moves the price. |
| ★★★ | News panel: `TOP BON` / `N BON` | Top bond-market stories | Context: why the market is moving. |
| ★★ | `FED`, `ECB`, `BOJ <GO>`; `CENB <GO>` for any other central bank | Decisions, statements, speakers, schedules | The speaker calendar is headline risk. Know who speaks today. |
| ★★ | `FOMS <GO>` | Fed statements and minutes | Small wording changes move the front end. |
| ★★ | `DOTS <GO>` | FOMC dot plot | The Fed's own path vs what the market prices in `WIRP`. |
| ★★ | `N ECO`, `NSE <GO>`, `NLRT <GO>` | Economic news, custom news searches, news alerts | Save a search for your topics and use it as a news-panel source. |
| ★★ | Auction tools | Government auction calendar and results. `AUCR` is the legacy function; Bloomberg has newer rates-supply tools. Type "auction" in the command line and pick from autocomplete. | Supply concession before an auction, and the tail or stop-through after it, drive the curve on auction days. |
| ★ | `ECST`, `ECFC`, `BYFC <GO>` | Economic statistics, economist forecasts, strategist bond-yield forecasts | Where the consensus is, and where it can be wrong. |
| ★ | `FCON <GO>` | Financial conditions | Tight financial conditions make central banks more dovish, and the other way round. |

---

## 5. Screen 3 – Curve, relative value and vol

| Priority | Function | Use it for | Why it matters |
|---|---|---|---|
| ★★★ | `GC <GO>` | Curve shape and change vs 1D / 1W / 1M; govt curve vs SOFR curve | The fastest read of what kind of move it is (bull or bear, steepener or flattener). |
| ★★★ | `FWCM <GO>`, `FWCV <GO>` | Forward matrix; forward curve analysis | Put your view in forward terms (for example 1y1y vs your rate call). Carry and roll-down. |
| ★★★ | `SWPM <GO>` | Pricing and risk. Set `SWDF <GO>` once so the default curves are SOFR, €STR, SONIA, TONA. | Correct DV01 and fair value. Wrong default curves mean wrong risk. |
| ★★ | `CRVF <GO>` | Find any curve: govt, swap, OIS, inflation, local markets | The starting point for adding curves to `GC`. |
| ★★ | `VCUB <GO>` | Swaption vol by expiry x tenor x strike | Is vol rich or cheap? How big a move is priced? |
| ★★ | `OMON <GO>` (load e.g. `TY1 Comdty` first) | Options on bond futures and SOFR futures: strikes, vol, open interest | Large open-interest strikes can pin or speed up price moves near expiry. |
| ★★ | `YAS <GO>`, `ASW <GO>` | Bond yield, spread and asset-swap analysis | Cash vs swaps relative value, bond by bond. |
| ★★ | `HS`, `HSA`, `HRA <GO>` | Historical spread, spread analysis, regression | Is today's spread extreme vs history? What drives it? |
| ★★ | `IVSP <GO>` | Futures invoice spreads | A clean way to trade swap spreads using futures. |
| ★ | `COC`, `TRA <GO>` | Cost of carry; total return | Carry and roll for cash bonds. |
| ★ | `XCCY <GO>` | Cross-currency basis | Drives FX-hedged yields for Japanese and European buyers of USTs, and the other way round. |
| ★ | `ICVS`, `CRV <GO>` | Build custom swap or bond curves | When the standard curve does not fit your book. |
| ★ | `GC3D <GO>` | Curve surface over time | Shows regime changes in curve shape. |
| ★ | `ILBE <GO>` | World inflation breakevens | Inflation pricing across countries. |
| ★ | `MARS <GO>` | Multi-asset risk | If your desk uses it for risk by bucket and scenarios. |

---

## 6. Screen 4 – Execution, flows and communication

| Priority | Function | Use it for | Why it matters |
|---|---|---|---|
| ★★★ | `IB <GO>` | Chats with brokers and dealers. Add keyword alerts. | Most colour and price discovery still comes through chat. |
| ★★★ | `FIT <GO>` | Multi-dealer composite prices for government bonds | Where the cash market is right now. |
| ★★★ | `ALRT <GO>` | One place to manage all your alerts | See section 8. |
| ★★ | `ALLQ`, `QMGR <GO>` | All dealer quotes for one bond; quote monitoring | Who is axed and how wide the market is. |
| ★★ | `TSOX`, `BLOT <GO>` | Bloomberg trade staging, execution and blotter | Only if your firm trades through Bloomberg. |
| ★★ | `DLV`, `CTM`, `EXS <GO>` | CTD and basis; list of contracts; expiry and delivery dates | Roll timing and CTD switch risk. |
| ★★ | `SDR`, `SDRV <GO>` | Public swap trade prints and volumes | See what size traded, in which tenor, and when. |
| ★ | `COT <GO>` | CFTC positioning (Traders in Financial Futures) | Crowded positions (leveraged funds vs asset managers) and the size of the basis trade. |
| ★ | `RUNS <GO>` | Build and send runs | For sell-side market making. |

---

## 7. Build spreads and flies with CIX

1. `CIX <GO>` and create a new custom index.
2. Enter the formula, for example `(USGG10YR Index - USGG2YR Index)*100`.
3. Save it with a short name like `2S10S`. Custom tickers are normally saved with a leading dot and the `U Index` yellow key, for example `.2S10S U Index`. Check the exact ticker CIX shows you after saving.
4. Add the ticker to Monitor B, chart it with `G` or `GIP`, and set alerts on it.

Tips:
- Multiply by 100 so everything is in bp.
- Decide your fly sign convention once (here + means belly cheap) and use it everywhere.
- Generic yields (`USGG...`) switch to the new on-the-run bond after auctions, so spread history can jump on those days. For serious RV, use specific bonds (CUSIP or ISIN) or a fitted curve.

---

## 8. Alerts to set

| Alert | Set in | Why |
|---|---|---|
| 10Y UST moves ±10 bp on the day, or breaks your key level | Monitor A or `ALRT` | You see big moves even when you are not looking. |
| 2s10s or 5s30s crosses your level | Your CIX ticker | Curve trades usually have clear levels. |
| Front SOFR contracts (e.g. `SFR2`, `SFR3`) move more than 8 to 10 bp | Monitor D | A policy repricing is under way. |
| `MOVE Index` above your threshold | Monitor F | Vol regime change: cut size, widen stops. |
| 5 minutes before high-relevance releases | `ECO` | Be at the desk. |
| Keywords such as "FOMC", "Fed chair", "ECB", "BOJ", "refunding", "auction", plus your bonds and tenors | `NLRT`, `IB` | Headlines and chats that matter to your book. |

---

## 9. Daily routine (Manila time, UTC+8)

### Key event times

| Event | Local time | Manila, northern winter (now) | Manila, northern summer |
|---|---|---|---|
| Japan CPI | 08:30 Tokyo | 07:30 | 07:30 |
| RBA decision | 14:30 Sydney | 11:30 (Oct to Apr) | 12:30 (Apr to Oct) |
| BoJ decision | No fixed time, usually around midday Tokyo | Late morning to early afternoon | Same |
| Europe open (cash bonds) | 08:00 Frankfurt | 15:00 | 14:00 |
| UK CPI | 07:00 London | 15:00 | 14:00 |
| Euro-area flash HICP | 11:00 Frankfurt | 18:00 | 17:00 |
| BoE decision | 12:00 London | 20:00 | 19:00 |
| ECB decision / press conference | 14:15 / 14:45 Frankfurt | 21:15 / 21:45 | 20:15 / 20:45 |
| US data (CPI, payrolls, retail sales, jobless claims) | 08:30 New York | 21:30 | 20:30 |
| US data (ISM, JOLTS, UMich sentiment) | 10:00 New York | 23:00 | 22:00 |
| US Treasury coupon auction results | About 13:00 New York | About 02:00 next day | About 01:00 next day |
| FOMC statement / press conference | 14:00 / 14:30 New York | 03:00 / 03:30 next day | 02:00 / 02:30 next day |
| CFTC COT report | Friday 15:30 New York | Saturday 04:30 | Saturday 03:30 |

Clock changes: the US moves on the 2nd Sunday of March and the 1st Sunday of November; Europe on the last Sunday of March and of October; Sydney is the other way round (summer time from the 1st Sunday of October to the 1st Sunday of April). In the few weeks when the US and Europe are out of step, check `ECO` for the exact time.

### The routine

| Time (Manila) | What to do | Pages |
|---|---|---|
| 07:00 to 08:30 | Overnight recap: who moved (global or local?), curve change, what is priced now vs yesterday, today's events and supply, overnight headlines and chats | `WB`, `GC` (vs 1D), `BTMM`, `WIRP`, `ECO`, `FIRS` / `TOP BON`, `IB` |
| 08:30 to 14:00 | Asia session: JGBs, ACGBs, China; BoJ and RBA days; overnight UST futures volume | Monitors A, C, F; `WIRP` (BoJ, RBA) |
| 14:00 to 20:00 | Europe: Bunds, gilts, euro-area data, ECB speakers | Monitors A, B, E; `ECO`; news |
| 20:30 or 21:30 | US data: read the surprise in `ECO`, then the `WIRP` repricing, then the curve (2s10s, flies), then vol | `ECO`, `WIRP`, Monitor B, `GIP`, `MOVE` |
| Late night | US auctions and FOMC. If you will not be at the desk, set alerts first. | `ALRT`, `NLRT` |
| End of day | Risk by bucket (DV01), note key levels, update RV charts | `MARS` or your risk system, `G`, `HS` |
| Weekly | Positioning and flows | `COT`, `SDRV`, `BYFC` |

---

## 10. What to focus on for your book

| If you mainly trade... | Live on these | Check often |
|---|---|---|
| Cash government bonds | `FIT`, `ALLQ`, `YAS`, `BTMM`, `GC`, auction tools | `ASW`, `COC`, repo rates in `BTMM` |
| Bond futures | `DLV`, `CTM`, `EXS`, `WBF`, Monitor C | `OMON`, `COT`, `IVSP` |
| Swaps / OIS | `SWPM`, `USSW`, `IRSB`, `WS`, `FWCM` | `SDR` / `SDRV`, `IVSP`, `XCCY` |
| Front end / STIR | `WIRP`, SOFR and fed funds strips, `BTMM`, `ECO` | `DOTS`, `FOMS`, `CENB` |
| Options / vol | `VCUB`, `OMON`, `MOVE Index`, `SWPM` | `ECO` (event dates), `WIRP` |
| Curve / RV | `GC`, CIX spreads, `HS` / `HRA`, `FWCM` | `GC3D`, `COC` / `TRA` |

### Event views (save each as a separate Launchpad view)

- **Central bank night:** `WIRP`, `FOMS` (statement comparison), `DOTS`, `GIP` on the front SOFR contract, `TY1` and 2s10s, a `FIRS` panel, `IB`.
- **Data day:** `ECO` filtered to the release, `WIRP`, `GIP` on 2Y and 10Y, `MOVE`, `FIRS`.
- **Auction day:** auction tools, `FIT` / `ALLQ`, `GIP` on 5s30s or the relevant fly, `IB`.
- **Futures roll or delivery:** `DLV`, `CTM`, `EXS`, `COT`, open interest in Monitor C.

---

## 11. How to build it in Launchpad

1. `BLP <GO>` (or the LPAD key) opens the Launchpad toolbar.
2. Create a new view and name it, for example `RATES - MAIN`.
3. **Monitors:** Launch > Monitor > Monitor Manager > Create New. In Properties give it a name and type tickers with their yellow key (or drag a ticker column in from Excel). Then open the Columns tab, search for the fields you want (up to 14 columns) and click Update.
4. **News panels:** Launch > Media/News > News/Research Panel, then choose a source (custom filter, news subject, or a monitor).
5. **Charts:** Launch > Chart > Chart Manager > Create New.
6. **Any Bloomberg function:** run it, then type `LLP <GO>` to put it into Launchpad (for example `WIRP <GO>`, then `LLP <GO>`).
7. **Link components** so they change ticker together: Tools > Group Manager.
8. **Start-up view:** Settings > Default View to Load.
9. Save the view. Build the event views the same way. You can send views to colleagues by Bloomberg message.

Menu names can differ a little between Launchpad versions. If something is not where this guide says, press `<HELP>` inside Launchpad, start from Tools > Sample Views, or ask the Help Desk (`<HELP><HELP>`). They can build a view with you over chat.

---

## 12. Common mistakes

- **Old LIBOR tickers and curves.** Use SOFR, €STR, SONIA and TONA tickers, and set `SWDF` defaults to these curves.
- **Spreads in % instead of bp.** Multiply by 100 in CIX.
- **Roll jumps in history.** Generic yields jump when the on-the-run bond changes. Generic futures (`TY1`) jump when the contract rolls. Check `EXS` for roll dates and use roll-adjusted settings in charts.
- **Mixed closing times.** Asia, Europe and New York close at different times. When you compare daily changes across markets, use the same snapshot time.
- **Too many windows.** If you do not look at a component every day, move it to an event view.

---

## 13. Beyond the terminal screen

- **Excel:** `=BDP("USGG10YR Index","PX_LAST")` for live values, `BDH` for the history of your levels and spreads.
- **BQuant:** `BQNT <GO>` for Python analysis, such as spread z-scores, curve PCA, and carry and roll screens.

---

## 14. One-page cheat sheet

| Area | Functions |
|---|---|
| Market snapshot | `BTMM` · `WB` · `WBF` · `USSW` · `IRSB` · `WS` · `FIT` · `ALLQ` |
| Policy and data | `WIRP` · `ECO` · `FED` · `ECB` · `BOJ` · `CENB` · `FOMS` · `DOTS` · `ECST` · `ECFC` · `BYFC` · `FCON` |
| Curve and RV | `GC` · `CRVF` · `FWCM` · `FWCV` · `SWPM` · `SWDF` · `ICVS` · `CRV` · `YAS` · `ASW` · `COC` · `TRA` · `IVSP` · `XCCY` · `HS` · `HSA` · `HRA` · `GC3D` · `ILBE` |
| Vol | `VCUB` · `OMON` · `MOVE Index` |
| Futures | `DLV` · `CTM` · `EXS` · `WBF` |
| Flows and positioning | `SDR` · `SDRV` · `COT` |
| News | `FIRS` · `TOP BON` · `N BON` · `N ECO` · `NSE` · `NLRT` |
| Tools | `BLP` · `LLP` · `CIX` · `G` · `GP` · `GIP` · `SGIP` · `ALRT` · `IB` · `MARS` · `BQNT` · `SECF` |

---

## References

- Bloomberg, *IRS & Structured Notes cheat sheet* (WIRP, USSW, IRSB, WS, VCUB, FWCM, FWCV, SWPM, SWDF, ICVS, IVSP, XCCY, FIRS, CENB, ILBE, SDR): https://cbpm.wku.edu.cn/sites/business.prod.dpmgr.wku.edu.cn/files/2023-07/irs_and_structured_notes_cheat_sheet.pdf
- Bloomberg, *Govt/Agency Trader key functionality* (WB, WBF, BTMM, FIT, ALLQ, TOP BON, HS, HRA, SGIP, COC, TRA): https://cbpm.wku.edu.cn/sites/business.prod.dpmgr.wku.edu.cn/files/2023-07/govt_agency_trader_sales_key_functionality.pdf
- Bloomberg, *Getting Started in Launchpad* (BLP, Monitor Manager, LLP, Group Manager): https://my.lerner.udel.edu/wp-content/uploads/BB-Getting-Started-in-Launchpad.pdf
- Bloomberg, *Economics function sheet* (ECST, ECFC, BYFC, FCON, ECWB): https://ftl.hsu.edu.hk/wp-content/uploads/2019/10/cs_economics.pdf
- Harvard Business School library, CRVF and GC how-to: https://www.library.hbs.edu/services/help-center/bloomberg-yield-curves
- CME Group, *Understanding SOFR Futures* (Bloomberg code SFR): https://www.cmegroup.com/education/articles-and-reports/understanding-sofr-futures
- CME Group, Bloomberg codes for US rates futures and options: https://www.cmegroup.com/articles/2024/bloomberg-codes-reference-sheet.html

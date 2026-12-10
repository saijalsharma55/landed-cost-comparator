# Landed Cost Comparator

A browser tool that shows which supplier is really cheapest once freight, customs duty, anti-dumping duty, the EU carbon border charge (CBAM) and the stock tied up by long lead times are counted, and how that answer changes when tariffs, freight or carbon costs move.

**Live demo:** https://saijalsharma55.github.io/landed-cost-comparator/

![Screenshot of the comparator](screenshot.png)

## The problem

Buyers often compare suppliers on the quoted price. In 2026 that is risky:

- **Tariffs and trade defence** change the picture overnight. The EU charges anti-dumping duties of 22.1% to 86.5% on certain steel fasteners from China, depending on the exporter.
- **CBAM**, the EU carbon border charge, entered its definitive phase on 1 January 2026. Importers of steel, aluminium and some other goods now pay for the CO₂ embedded in them, and the share they pay rises every year until 2034.
- **Freight shocks** (Red Sea rerouting, port congestion) hit sea routes far more than road routes from nearby countries.
- **Long lead times** mean more stock sitting in the pipeline and in safety stock, which costs money.

## What the tool does

- Compares four suppliers (Italy, Türkiye, China, India) for two sample parts: steel bolts and car brake pads
- Builds a landed cost per unit from price, freight, duty, anti-dumping, new tariffs, CBAM and stock holding cost, shown as stacked bars
- Names the cheapest option and how far ahead it is
- **What-if sliders:** a new tariff on any origin country, a freight spike on sea, road, air or all modes, the CBAM phase-in year (2026 → 2034), and the yearly holding cost
- **Break-even:** tells you how big a tariff would have to be before the cheapest supplier loses its place
- **Use your own data:** pick *Your own part*, set the part name, unit and weight, tick CBAM if it applies, then type each supplier's quote, freight, duty, anti-dumping rate, CO₂ intensity and lead time. Add or remove suppliers as needed.
- Where the inputs come from in a real job: price from supplier quotes (RFQ), freight from the forwarder or 3PL, duty and anti-dumping from TARIC, CO₂ intensity from the supplier or EU default values, lead time from the supplier

## Sample findings (illustrative data)

- **Steel bolts:** China has the lowest quote (€22), but after the 39.6% anti-dumping duty it lands at about €38. India lands cheapest (≈ €32), Türkiye second (≈ €36).
- If sea freight doubles, **Türkiye** draws level with India, and any bigger spike makes it the cheapest, thanks to road transport and 0% duty under the EU–Türkiye customs union.
- **Brake pads** (no anti-dumping, not in CBAM): China stays cheapest until a further tariff of about 14%; then India takes over.

## Method

- Customs value = price + freight. Duty, anti-dumping and new tariffs are percentages of it.
- CBAM = weight × CO₂ intensity × certificate price (€75.36/t, first quarterly price, 2026) × phase-in share (2.5% in 2026, rising to 100% in 2034).
- Stock tied up = cost so far × yearly holding rate × (lead time × 1.5 ÷ 365): pipeline plus extra safety stock.
- Not included: import VAT, currency, minimum order quantities, quality and supplier risk.

## Sources for the rates

- EU–Türkiye customs union: zero duties on covered industrial goods (European Commission, Access2Markets)
- Anti-dumping on iron or steel fasteners from China: Commission Implementing Regulation (EU) 2022/191
- CBAM definitive regime from 1 January 2026; screws and bolts of CN 7318 in scope
- EU duty on heading 8708 (vehicle parts) ranges from 0% to 4.5%

Duty rates in the tool are illustrative starting points. Always confirm the rate for an exact product code in TARIC. All prices, freight costs and CO₂ intensities are invented for demonstration.

## About

Built by **Saijal Sharma**, MSc Business Economic Sciences (University of Palermo), as a portfolio project for supply chain, logistics and procurement roles. I defined the problem, the cost model and the scenarios; the code was written with AI assistance (Claude).

[LinkedIn](https://linkedin.com/in/saijal-sharma) · [Master Data Health Checker](https://saijalsharma55.github.io/master-data-health-checker/)

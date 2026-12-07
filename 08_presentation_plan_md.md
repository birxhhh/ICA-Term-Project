# Presentation Plan (5 minutes)

## Slide 1 — Question and scope
**Headline:** How did construction prices in Pakistan change over one year, and do urban and rural areas pay different prices?  
Say that the data is real PBS (Pakistan Bureau of Statistics) data: 62 centres (35 urban, 27 rural) over 13 months, Sep 2025 to Sep 2026. All prices are in PKR.

## Slide 2 — Dataset and quality checks
Show the data: 806 rows, one row per centre per month, with materials, daily wages and fuel prices. Report that PBS writes `-` for "no price", so we read it as missing and did not fill it in. Report 663 truly missing prices in 34 of 62 centres, no duplicate rows, and 160 odd values (out of 9,919 prices) that were flagged but kept. Explain that some items are only collected in one survey (cement blocks, iron bars and enamel paint in urban only; carpenter in rural only).

## Slide 3 — What rose, and by how much
Show the bar chart of median % change, Sep 2025 to Sep 2026. State the exact values: diesel +47.8%, petrol +41.6%, bricks +17.2%, cement +10.4%, unskilled labour +10.4%, iron bars +6.9%. Plumber and electrician rates showed 0% change. Add the line chart: wages stayed flat until May 2026, while fuel jumped in March and April 2026.

## Slide 4 — Urban vs. rural gap
Show the urban premium in Sep 2026: bajri +16.0%, unskilled labour +5.8%, cement +0.9%, bricks +1.3%. Point out that most items are close in both areas, and that differences between centres can be bigger than the urban/rural gap (bricks cost 2.1× more in Gujranwala than in Nawabshah). Use words like "is higher in", not "causes".

## Slide 5 — Prediction, actions and limits
Briefly show the simple cement price model (Ridge, trained on Sep 2025–Jun 2026, tested on Jul–Sep 2026) beside the "same as last month" baseline. Say what it cannot tell us. Give one action linked to a result (what, who, where, how we will know), and call any future goal an illustrative target, not a forecast. Close with the limits: only 13 months, missing values, province added by us, one national fuel price, and no causal claims.

## Likely questions
**Q: Is this real data?**  
A: Yes, it is from the Pakistan Bureau of Statistics. Each value is a centre average, not one shop or one worker.

**Q: Did you fill in the missing prices?**  
A: No. Missing values were left as missing. Filling them would add made-up numbers.

**Q: Do fuel prices cause material prices to rise?**  
A: No. We only see that they moved together in some months. Our data cannot show cause.

**Q: Why are there no urban/rural comparisons for iron bars or carpenters?**  
A: PBS only collects them in one survey, so a fair comparison is not possible.

**Q: How good is the prediction model?**  
A: Use the final test numbers from the notebook. It is an estimate based on 13 months, not a promise about the future.

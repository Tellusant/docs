---
robots: noindex, nofollow
sitemap: false
---

# Decomposing World GDP Growth: The Demographic Contribution

TelluBase | Methodological note | December 18, 2026

## 1. Rationale

> Yesterday I wrote that world GDP will grow 2.9% next year and 0.9% of this comes from demographic changes. But it now struck me as wrong. I took global GDP growth and divided by total working age-pop growth = 2%, and working-age pop growth is 0.9%.
>
> However, while mathemaically correct, this does not capture that most GDP growth is in affluent or mid-income countries, and most working-age pop growth is in poor countries. Mixing them like this makes no sense.
>
> Should I look at each country's numbers and then add them up using a weight for each, or use median. What's the most appropriate way to get realistic results.

Your concern is well founded. The original calculation is mathematically correct as a global accounting identity, but it is not a good estimate of the economic contribution of demographic change.

**You are implicitly assuming that an additional working-age person in a low-income country contributes as much to global GDP as an additional working-age person in a high-income country.**weights. A median is inappropriate because the objective is to explain aggregate output growth, not the experience of a typical country.

## 2. Basic two-part decomposition

For country $i$, let $Y_i$ be real GDP, $W_i$ working-age population, and $Q_i=Y_i/W_i$ output per working-age person.

$$Y_i=W_iQ_i$$

Define the base-year GDP weight:

$$w_i=\frac{Y_{i,0}}{\sum_jY_{j,0}}$$

The demographic contribution is:

$$D=\sum_i w_i\left(\frac{W_{i,1}}{W_{i,0}}-1\right)$$

This is equivalent to calculating counterfactual GDP in every country with output per working-age person held constant, then summing across countries. The remaining contribution is world GDP growth minus $D$.

Excel, with named ranges:

```excel
=SUMPRODUCT(GDP_2026,WAP_2027/WAP_2026-1)/SUM(GDP_2026)
```

## 3. Preferred three-part decomposition

Let $P_i$ denote total population, $A_i=W_i/P_i$ the working-age share, and $Q_i=Y_i/W_i$ output per working-age person.

$$Y_i=P_i A_i Q_i$$

The three components are:

- **Population growth:** changes in total population.
- **Age structure:** changes in the working-age share of population.
- **Economic performance:** changes in output per working-age person.

The first two together represent the demographic contribution.

### Exact additive implementation

Use a sequential counterfactual, introducing population first, age structure second, and economic performance last. Define country-level growth factors:

$$p_i=P_{i,1}/P_{i,0},\qquad a_i=A_{i,1}/A_{i,0},\qquad q_i=Q_{i,1}/Q_{i,0}$$

Then calculate global contributions:

$$C_P=\sum_i w_i(p_i-1)$$

$$C_A=\sum_i w_i p_i(a_i-1)$$

$$C_Q=\sum_i w_i p_i a_i(q_i-1)$$

These sum exactly to global GDP growth:

$$g_Y=C_P+C_A+C_Q$$

Moreover, $C_P+C_A=D$ exactly, preserving the original demographic counterfactual. The ordering is a methodological convention: the population-age interaction is assigned to age structure, and interactions with economic performance are assigned to economic performance. This is intentional. A symmetric logarithmic-mean decomposition is an alternative if order neutrality is preferred, but its demographic subtotal will generally differ from the constant-output counterfactual.

### Excel implementation

Create country-level helper columns for the three growth factors and calculate:

```excel
Population:  =SUMPRODUCT(GDP_2026,p-1)/SUM(GDP_2026)
Age structure: =SUMPRODUCT(GDP_2026,p,a-1)/SUM(GDP_2026)
Economic performance: =SUMPRODUCT(GDP_2026,p,a,q-1)/SUM(GDP_2026)
```

Here `p`, `a`, and `q` denote named ranges of growth factors, not percentage growth rates. Multiply by 100 to express results in percentage points, or format as percentages and label the contributions appropriately.

## 4. Aggregation conventions

- Use real GDP in comparable common-currency units, with consistent valuation across both years. Do not introduce exchange-rate movements into real growth.
- Calculate both market-exchange-rate and PPP versions if useful. The headline decomposition must use the same weighting and aggregation convention as the headline GDP forecast.
- Use a consistent working-age definition across countries and years (e.g., ages 15–64).
- Use the same country coverage in all components; exclude aggregate regional rows to avoid double counting.
- For annual analysis, update GDP weights each year. Verify that the contributions reconcile to the corresponding aggregate growth rate. If the published headline uses a different chain-weighting convention, reconcile that difference explicitly.

## 5. Interpretation and reporting

| Indicator | 2027 (PPP) |
|---|---:|
| World real GDP growth | 2.899 % |
| Population contribution | 0.368 pp |
| Age-structure contribution | −0.028 pp |
| Total demographic contribution | 0.340 pp |
| Economic performance contribution | 2.560 pp |

The demographic contribution is an accounting estimate, not a causal estimate. Economic performance includes employment, participation, hours worked, capital intensity and productivity; it should not be labeled pure productivity growth.

The calculated 2027 demographic contribution is approximately 0.34 percentage points at PPP. The original 0.9% figure is global working-age population growth, not the recommended GDP-weighted demographic contribution.

## 6. Methodological precedents

The proposed approach is consistent with established growth-accounting frameworks, although the specific global aggregation and sequential allocation above are proposed TelluBase conventions, not claimed to be identical to those institutions' methods.

- OECD (2023), [OECD Regional Outlook 2023, Box 3.1: Making the link between GDP per capita and labour productivity](https://www.oecd.org/en/publications/2023/10/oecd-regional-outlook-2023_3a6174ba/full-report/component-7.html). Separates working-age share, employment relative to working-age population, and output per employed person.
- OECD (2021), [The long game: Fiscal outlooks to 2060 underline need for structural reform](https://www.oecd.org/content/dam/oecd/en/publications/reports/2021/10/the-long-game-fiscal-outlooks-to-2060-underline-need-for-structural-reform_93bcf0c3/a112307e-en.pdf#page=44). Separates demographic structure, labour utilisation, capital intensity and efficiency in long-term growth analysis.
- Deutsche Bundesbank (June 2026), [The impact of demographic change on labour supply and growth in Germany – challenges and scope for action](https://publikationen.bundesbank.de/publikationen-en/reports-studies/monthly-reports/monthly-report-june-2026-998078?article=the-impact-of-demographic-change-on-labour-supply-and-growth-in-germany-challenges-and-scope-for-action-998650). The supplementary section on the arithmetic contribution of demographic ageing decomposes GDP into population, age structure, labour force participation and output per labour force member.

## 7. Annual reweighting and chain linking

*Methodological update, December 22, 2026.*

Annual reweighting is the TelluBase standard. For each growth year $t$, use the preceding year's country GDP shares, calculated from constant-value GDP:

$$w_{i,t-1}=\frac{Y_{i,t-1}}{\sum_j Y_{j,t-1}}$$

Define annual growth factors $p_{i,t}=P_{i,t}/P_{i,t-1}$, $a_{i,t}=A_{i,t}/A_{i,t-1}$ and $q_{i,t}=Q_{i,t}/Q_{i,t-1}$. The annual contributions are:

$$C_{P,t}=\sum_i w_{i,t-1}(p_{i,t}-1)$$

$$C_{A,t}=\sum_i w_{i,t-1}p_{i,t}(a_{i,t}-1)$$

$$C_{Q,t}=\sum_i w_{i,t-1}p_{i,t}a_{i,t}(q_{i,t}-1)$$

$$g_{Y,t}=C_{P,t}+C_{A,t}+C_{Q,t}$$

The demographic subtotal is $D_t=C_{P,t}+C_{A,t}$. The weights change every year: 1970 uses 1969 GDP, 2027 uses 2026 GDP, and 2050 uses 2049 GDP. The available 1969 data therefore support 81 annual growth observations from 1970 through 2050.

### Chain-weighting terminology

The use of preceding-period GDP shares follows a Laspeyres-type weighting principle. Annual reweighting and chain linking are distinct operations: the former updates the economic weights, while the latter compounds annual aggregate growth factors into a continuous index. This is not a Fisher chain-volume index, nor does it require recalculating national GDP volume measures.

With additive constant-value GDP and consistent country coverage, the linked aggregate index is:

$$I_{1969}=100,\qquad I_t=I_{t-1}(1+g_{Y,t})=100\frac{\sum_iY_{i,t}}{\sum_iY_{i,1969}}$$

Annual contributions are exactly additive within each year. Do not independently compound the three contributions and expect them to sum to cumulative GDP growth. If additive cumulative contributions to index growth are required, accumulate $I_{t-1}C_{k,t}$ for each component $k$; their sum across components and years equals $I_T-100$.

### Recommended wording for publications

> World GDP growth is decomposed into three components: population growth, changes in age structure, and economic performance. The decomposition uses annually updated country weights based on each country's share of world GDP at constant values in the preceding year. Annual aggregate growth rates can be chain-linked into a continuous index.

The shorthand **chain-weighted GDP growth decomposition** is appropriate when the annual weighting convention is explicitly defined and the series is chain-linked. For annual contributions alone, **annually GDP-weighted growth decomposition** is the more precise term.

### Historical analysis

The 1970–2050 analysis uses annual reweighting throughout. A fixed-1970-weight series may be retained as a research counterfactual, but not as the headline measure.

## 8. Preliminary findings: 1970–2050

*Empirical update, December 22, 2026.*

Source: TelluBase, `tData` in `GDP growth decomposition TEST.xlsx`. The balanced panel contains 213 countries and territories and 17,466 country-year observations for 1969–2050. The 1969 observations provide the initial weights. Results below were recalculated from the source data using annual preceding-year GDP weights.

### Constant PPP GDP (`GDPcoP`)

| Indicator | 1970 | 2027 | 2050 |
|---|---:|---:|---:|
| Population contribution | 1.407 | 0.368 | 0.005 |
| Age-structure contribution | 0.243 | −0.028 | −0.410 |
| Total demographic contribution | 1.650 | 0.340 | −0.405 |
| Economic performance contribution | 2.893 | 2.560 | 2.582 |
| World real GDP growth | 4.544 | 2.899 | 2.177 |

Contributions are in percentage points; total GDP growth is in percent. Rounding may affect displayed sums.

### Constant market exchange rate GDP (`GDPcoU`)

| Indicator | 1970 | 2027 | 2050 |
|---|---:|---:|---:|
| Population contribution | 1.297 | 0.296 | −0.060 |
| Age-structure contribution | 0.238 | −0.114 | −0.416 |
| Total demographic contribution | 1.536 | 0.182 | −0.476 |
| Economic performance contribution | 2.146 | 2.567 | 2.536 |
| World real GDP growth | 3.681 | 2.750 | 2.060 |

Contributions are in percentage points; total GDP growth is in percent. Rounding may affect displayed sums.

### Interpretation

- The GDP-weighted demographic contribution in 2027 is 0.34 percentage points at PPP, compared with approximately 0.9% global working-age population growth. It accounts for about 12% of projected GDP growth rather than about 31%.
- At PPP, the demographic contribution falls from +1.65 percentage points in 1970 to −0.41 in 2050, a decline of approximately 2.06 percentage points in annual growth contribution.
- By 2050, the PPP-weighted population contribution is nearly zero, while the age-structure contribution is negative. Economic performance must offset this demographic drag to sustain positive growth.
- Economic performance contributes broadly similar amounts in the three selected PPP years; the demographic component changes much more markedly. This comparison does not imply that economic performance is stable throughout the intervening years.
- Market exchange rate weighting produces a lower demographic contribution in all three selected years, illustrating the importance of the valuation convention.

### Next steps and limitations

Regional calculations are now available for EU, TelluReg, IMFclass and TelluSubreg in the v3 workbook; further interpretation remains to be undertaken. Plot the annual three-part contributions across 1970–2050, distinguishing historical observations from forecasts. The results are accounting contributions, not causal estimates. The GDP valuation labels follow the interpretation of the source column names; the historical/forecast cutoff has not yet been supplied. The current Excel implementation relies on source row order; stronger key-based integrity checks can be introduced in a future version.

## 9. Comparison of six major economies

Source: TelluBase GDP growth decomposition v3.xlsx, `PPP comparison` and `MER comparison`. Both worksheets cover 1970–2050. The five individual countries are decomposed directly, without cross-country weighting. The EU is aggregated using preceding-year country GDP shares and a fixed current-membership definition.

### 2027 forecast (constant PPP GDP)

| Economy | Population | Age structure | Demographic total | Economic performance | GDP growth |
|---|---:|---:|---:|---:|---:|
| USA | 0.49 | −0.40 | 0.09 | 2.01 | 2.10 |
| China | −0.23 | 0.28 | 0.05 | 3.37 | 3.42 |
| India | 0.85 | 0.23 | 1.08 | 4.51 | 5.59 |
| Japan | −0.57 | −0.03 | −0.60 | 1.31 | 0.72 |
| UK | 0.52 | 0.01 | 0.53 | 0.96 | 1.49 |
| EU | −0.10 | −0.40 | −0.50 | 1.92 | 1.42 |

Contributions are in percentage points; GDP growth is in percent. Rounding may affect displayed sums. The world demographic contribution is +0.34 percentage points.

India retains a substantial demographic dividend, while the UK also benefits from population growth. In the USA, a declining working-age share largely offsets population growth; in China, an increasing working-age share offsets population decline in 2027. Japan and the EU experience demographic drag, primarily from population decline in Japan and changes in age structure in the EU. These contrasts illustrate why the three-part decomposition is more informative than population growth alone.

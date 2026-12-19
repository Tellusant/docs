# Decomposing World GDP Growth: The Demographic Contribution

TelluBase | Methodological note | December 18, 2026

## 1. Rationale

World GDP is forecast to grow by 2.9% in 2027, while the global working-age population is forecast to grow by 0.9%. Subtracting the latter from the former is a valid first-order global accounting decomposition, but it does not adequately measure the economic contribution of demographics.

Working-age population growth is concentrated in poorer countries, where output per working-age person is generally lower. A global population-weighted calculation obscures this geographic composition effect.

The recommended approach is to decompose growth within each country and aggregate the contributions using base-year GDP weights. A median is inappropriate because the objective is to explain aggregate output growth, not the experience of a typical country.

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

| Indicator | 2027 |
|---|---:|
| World real GDP growth | 2.9% |
| Population contribution | To be calculated |
| Age-structure contribution | To be calculated |
| Total demographic contribution | Sum of preceding two contributions |
| Economic performance contribution | To be calculated |

The demographic contribution is an accounting estimate, not a causal estimate. Economic performance includes employment, participation, hours worked, capital intensity and productivity; it should not be labeled pure productivity growth.

The actual 2027 demographic contribution has not yet been calculated. The original 0.9% figure is global working-age population growth, not the recommended GDP-weighted demographic contribution.

## 6. Methodological precedents

The proposed approach is consistent with established growth-accounting frameworks, although the specific global aggregation and sequential allocation above are proposed TelluBase conventions, not claimed to be identical to those institutions' methods.

- OECD (2023), [OECD Regional Outlook 2023, Box 3.1: Making the link between GDP per capita and labour productivity](https://www.oecd.org/en/publications/2023/10/oecd-regional-outlook-2023_3a6174ba/full-report/component-7.html). Separates working-age share, employment relative to working-age population, and output per employed person.
- OECD (2021), [The long game: Fiscal outlooks to 2060 underline need for structural reform](https://www.oecd.org/content/dam/oecd/en/publications/reports/2021/10/the-long-game-fiscal-outlooks-to-2060-underline-need-for-structural-reform_93bcf0c3/a112307e-en.pdf#page=44). Separates demographic structure, labour utilisation, capital intensity and efficiency in long-term growth analysis.
- Deutsche Bundesbank (June 2026), [The impact of demographic change on labour supply and growth in Germany – challenges and scope for action](https://publikationen.bundesbank.de/publikationen-en/reports-studies/monthly-reports/monthly-report-june-2026-998078?article=the-impact-of-demographic-change-on-labour-supply-and-growth-in-germany-challenges-and-scope-for-action-998650). The supplementary section on the arithmetic contribution of demographic ageing decomposes GDP into population, age structure, labour force participation and output per labour force member.

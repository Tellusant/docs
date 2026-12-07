---
title: "ENSO: El Niño, La Niña, The Southern Oscillation"
description: "El Niño and La Niña are notoriously unpredictable, almost chaotic. Here we see the history graphically. I also discuss commodity price trading based on the data."
date: 2026-12-03
image: /assets/soca/social-card-enso.png
---

# ENSO: El Niño, La Niña, The Southern Oscillation

 <a href="{{ site.company.url }}" target="_blank" style="color: black; text-decoration: none;"><i>By {{ site.company.name }}</i></a> <span> | </span>*2026-12-03*

**Data till end of October**  

El Niño and La Niña are notoriously unpredictable, almost chaotic. Here we see the history graphically. I also discuss commodity price trading based on the data.

## Southern Oscillation Characteristics

The Southern Oscillation is the shifting currents in the Pacific Ocean near South America. Depending on how it shifts we get a warm weather phenomenon called El Niño or a cold weather phenomenon called La Niña. It affects not only South America, but also North America and Africa, and sometimes beyond. On average, there is an El Niño every 4 years and a La Niña every 5 years.

Agricultural yields and commodity prices for many crops are heavily influenced by the Southern Oscillation. In 2024, cocoa prices spiked because of a strong El Niño negatively impacting production in west Africa.

We track the Southern Oscillation systematically because some of our clients have an intense interest in how it evolves. The graph below shows the trend since 2000.

<p align="center">
<img  src="assets/images/enso/s.canback-tellusant-enso-recent-history.svg" width="700" alt="S.Canback, Tellusant: Southern oscillation">
</p>

[`See the full Southern Oscillation graph 1950– here.`](southern-oscillation-long-graph.md)  

[`Find the underlying data for the "Oceanic Niño Index" here.`](https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt)  

## Predicting Commodities Prices

Once there are measurable signs of an El Niño (not only modelled signs) it is possible to predict commodity prices.

> Formally, with NINO being El Niño part of the Southern Oscillation, *E* being evidence of the event, and *δ*
the historical price shock for the event:
>
> $$\Delta P_{t+h} = \mathbb{P}(\text{NINO} \mid E_t) \cdot \delta_{\text{strong}} + \mathbb{P}(\text{NINO} \mid E_t)^c \cdot \delta_{\text{weak}}$$  
{: .blockcomment}

This is surely known to commodities futures traders like John W. Henry & Company, just as we know it.

## Trading on Commodities Prices

Having the price insight tradeable for a gain in a futures contract is a different thing. Traders have a second ***secret*** insight that they combine with the ENSO insight.

> Formally, with *S* being the secret, this takes the form: 
>
> $$\Delta P_{t+h} = \mathbb{P}(\text{NINO} \cap S \mid E_t) \cdot \delta_{\text{strong}} + \mathbb{P}(\text{NINO} \cap S \mid E_t)^c \cdot \delta_{\text{weak}}$$  
{: .blockcomment}

> or, if *S* is contingent on the NINO event:</p>
> 
> $$\sloppy\Delta P_{t+h} = \underbrace{\left[ \mathbb{P}(S \mid \text{NINO}) \cdot \mathbb{P}(\text{NINO} \mid E_t) \right]}_{\text{Joint contingency}} \cdot \delta_{\text{strong}} + \left[ \mathbb{P}(S \cap \text{NINO} \mid E_t) \right]^c \cdot \delta_{\text{weak}}$$  
{: .blockcomment}

This is what futures traders act on. Such firms would be fools to divulge their secrets (*S*). Neither do we.

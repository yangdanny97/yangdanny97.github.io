---
layout: post
title: "Did New Trash Cans Reduce Littering in Long Island City?"
description: "Do new trash cans make an impact on littering in Long Island City? Where should new trash cans be installed next?"
date: 2026-12-24
category: "Vis"
tag: "Technical"
---

Ever since I started picking up trash with [Adopt Your Spot](https://yangdanny97.github.io/blog/2024/12/20/adopt-your-spot), a community cleanup program in NYC, I've been curious about what actually helps reduce littering.

In August 2026, the Long Island City Partnership (which runs the local business improvement district) installed ~40 new Bigbelly trash cans around the neighborhood. Did they make a difference?

In this blog post, I use publicly available data to try and answer the following questions:

- Did the new trash cans make an impact on littering?
- Where should new trash cans be installed in the future?

To set the stage, here is a map of Long Island City, with the new and existing trash cans marked. As you can see, most trash cans in the neighborhood are located along 3 corridors: Vernon Blvd, Jackson Ave, and Queens Plaza.

<p align="center">
  <img height="500" src="https://yangdanny97.github.io/misc/trash_cans/trash_cans.png">
</p>

# Datasets

The specific datasets for this analysis are linked here:

- [LIC BID: Bigbelly placement map](https://www.longislandcityqueens.com/business/marketing/bigbelly-advertising/#:~:text=LICP%20Bigbelly%20Receptacle%20Placements%20Map)
- [NYC open data: 311 complaints](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9/about_data)
- [NYC open data: DSNY litter basket inventory](https://data.cityofnewyork.us/Environment/DSNY-Litter-Basket-Inventory/8znf-7b2c/about_data)

# Did the new trash cans make an impact on littering?

This question looks simple but is actually quite tricky to answer, because of one main reason: there isn't a single measure for "amount of littering".

Without doing lots of fieldwork to count the amount of litter on the street, I had to settle for an imperfect measure that is more readily available: 311 complaints related to trash (littering, overflowing trash cans, rodents, etc) in the neighborhood.

After filtering for the trash-related complaints within the boundaries of the (arbitrarily chosen) study area, I then split the data temporally.

The naive approach is to compare the three months before the trash cans were installed (May - July 2026) with the three months after the trash cans were installed (September - November 2026).

From previous experience [working with 311 rodent complaints](https://nightingaledvs.com/making-rat-revolution/), I know that at least some of the difference between the two periods can be attributed to seasonal differences in human & animal behavior. To control for that, I decided to also look at the same months in 2025. 

The bar chart below shows monthly littering complaints within the boundaries of the Long Island City Business Improvement District.

<p align="center">
  <img width="700" src="https://yangdanny97.github.io/misc/trash_cans/lic_monthly_bars.png">
</p>

Littering complaints within the BID boundaries declined 24% in 2025 and 36% in 2026 between the two comparison periods, showing that seasonality had a big impact but also leaving a 12% gap that the new trash cans could have partially contributed to.

Focusing on areas within 100ft of one of the new trash cans, complaints rose from 11 to 15 in 2025 and fell from 19 to 9 in 2026. While promising, the numbers are too small to be significant.

Next, I calculated a density distribution of complaints for each of the four time periods and put it on a map. As you can see, it looks pretty noisy. 

<p align="center">
  <img height="500" src="https://yangdanny97.github.io/misc/trash_cans/complaints.png">
</p>

There are some areas that are consistently hotspots across all four maps, but it's impossible to tell if the trash cans made a difference just by eyeballing the maps.

<details markdown="1">
<summary>Aside</summary>

I could go even further with these density rasters by subtracting the two rasters for a year to get the difference for that year, and then subtracting the differences of 2025 and 2026 to get a difference of the differences. My intuition is that this just compounds the noise in the data and the result is not meaningful.

</details>

<br/>

Therefore, the answer to the original question of "Did the new trash cans make an impact on littering?" is that the very limited data we have seems to support it, but there is too much noise to say for sure.

# Where should new trash cans be installed in the future?

Looking at the maps from the previous section, we can see that hotspots do not always correspond with existing locations for trash cans.

One way to determine where to put additional trash cans is to see which places have high 311 complaints but no existing trash cans.

Below is a map that makes those hotspots clear. Using the 311 density distribution from September to November 2026, I took top 10% of the nonzero values and carved out a 100ft radius around all existing trash cans.

<p align="center">
  <img height="500" src="https://yangdanny97.github.io/misc/trash_cans/proposed.png">
</p>

The 311 data shows that areas with the most littering complaints are mostly outside of the three main corridors with trash cans. The hotspots correspond with areas that have businesses and foot traffic, but few public trash cans.

The newly installed trash cans are a step in the right direction, with some being located a full block away from existing trash cans, but the map shows that large gaps still remain.

# Limitations

The biggest factor limiting this analysis is data quality.

I mentioned noise in the 311 data several times earlier. Where does all this noise come from?

Part of it is that there just isn't all that much data. The vast majority of random littering is unreported, and it's unclear how much 311 reports are correlated with the amount of litter on the ground. Each period contains 400-600 data points inside the study area, which is sparse enough that it can be easily skewed by specific individuals.

For example, one trash can near the top right of the study area received 25 reports of overflowing in 3 months, possibly made by the same person.

There are also other confounding factors that could affect littering trends, which are hard to control for just by comparing two different years:

- Temperature variation between the years
- Changes in the routing and number of private street cleaners in the neighborhood
- Added/removed construction sites in the neighborhood

Even the trash can dataset is incomplete. In particular, the description of the dataset notes that:

> There is often a lag time between a change in basket type or location and the reflection of that change in this dataset. 

and

> This dataset does not comprehensively track public litter baskets placed by other City, State, or Federal agencies, though a limited number of baskets owned by the NYC Department of Parks and Recreation are included in this dataset.

On my walks around the neighborhood, I've noticed several trash cans that aren't in the dataset, mostly near the waterfront.

# Conclusion

I think the biggest takeaway I have is that 311 data is tricky to use for analysis at very fine granularities due to the sparseness of some complaint types.

What data would we need to be more confident?

Beyond doing periodic littering surveys of random places in the neighborhood, it would be interesting to approach this from the reverse direction by measuring how much trash is collected from each trash can in a given month.

As far as I can tell this data does not exist, since DSNY only weighs trash by the truckload.

At the end of the day, this was an interesting project that showed both the value and limitations of open data, and demonstrated a quantitative way of deciding the placement of future trash cans in my neighborhood.











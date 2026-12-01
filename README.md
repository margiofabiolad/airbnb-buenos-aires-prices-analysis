# Airbnb Buenos Aires — Price Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/margiofabiolad/airbnb-buenos-aires-prices-analysis/blob/main/airbnb_price_analysis.ipynb)

An exploratory data analysis of 27,000+ Airbnb listings in Buenos Aires, identifying
what drives nightly price differences across the city.

## What this project does

Starting from raw listing data, this notebook:

1. **Cleans the data** — converts price from text (`"$185,388.00"`) to a numeric
   field, drops listings with no price (~6.5% of the raw data, since they can't be
   used in a price analysis), and removes a further ~1% of listings with clearly
   erroneous prices (data entry errors), identified via percentile analysis.
2. **Explores price distribution** across the dataset.
3. **Analyzes three key drivers of price:**
   - Neighbourhood (location)
   - Room type (entire home, private room, shared room)
   - Guest capacity (`accommodates`)
4. **Identifies and corrects a comparison bias** — an initial neighbourhood price
   comparison mixed different room types together, which distorted the result.
   Once corrected (comparing entire homes only, across neighbourhoods), the
   conclusion changes meaningfully.

## Key finding

![Median price by neighbourhood, entire homes only](airbnb_portfolio_preview.png)

Palermo — the neighbourhood with by far the most listings — initially looked only
moderately priced when comparing all room types mixed together. But once compared
like-for-like (entire homes/apartments only), Palermo is in fact the most expensive
of the 8 neighbourhoods with the most listings — though by a modest margin
(median ~117,000 ARS per night vs. ~112,000 for Belgrano, the runner-up). This is
consistent with Palermo being the most in-demand, touristic area in the city.

This is a practical illustration of why controlling for confounding variables
matters before drawing conclusions from grouped comparisons.

## Tools

- Python
- pandas
- matplotlib

## Data source

The dataset (listings.zip) is included in this repository.

[Inside Airbnb](http://insideairbnb.com/) — detailed listings data for Buenos Aires.

## About

Built by [Margionet](https://github.com/margiofabiolad) — physicist transitioning
into data analysis, with a background in statistical research from astrophysics.

Built with assistance from Claude (Anthropic); analysis reviewed and interpreted by the author.

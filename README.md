# Retail Product Recommendation System

A simplified "customers who bought this also bought that" recommendation engine, built from real UK online retail transaction data.

## Overview

This project explores how retailers like Amazon generate product recommendations using purchase history — rebuilt at a smaller scale using the [Online Retail II dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository (1M+ real transactions, Dec 2009 – Dec 2011).

## What it does

- Cleans ~1.07M raw transaction rows (removes missing customer IDs, cancelled orders, returns, invalid prices)
- Groups purchases by invoice to find which products are frequently bought together
- Returns the top co-purchased products for any given item

## Example result

Customers who bought **REGENCY CAKESTAND 3 TIER** also frequently bought:
- ROSES REGENCY TEACUP AND SAUCER
- GREEN REGENCY TEACUP AND SAUCER
- WHITE HANGING HEART T-LIGHT HOLDER
- PINK REGENCY TEACUP AND SAUCER

The pattern makes real business sense — customers buying a cakestand also buy matching teacups, a genuine "complete the set" behaviour.

## Tools used

- Python
- Pandas
- Matplotlib

## Limitations / next steps

- **Cold start problem**: new products with no purchase history can't be recommended
- **No time-awareness**: doesn't distinguish lasting preferences from seasonal buying patterns
- **Not personalised to the individual customer** — recommendations are product-based, not customer-based. A more advanced system would combine both.

## Dataset source

Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D. Licensed under CC BY 4.0.

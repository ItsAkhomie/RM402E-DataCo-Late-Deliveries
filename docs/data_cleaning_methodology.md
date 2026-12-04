# Data cleaning methodology

## Step 1 — Handling missing values

Removed the completely empty product description column and unnecessary
postcode fields. The order postcode column alone contained 86.24%
missing values.

## Step 2 — Checking duplicate data

Verified that all order-item IDs are unique and removed six redundant
columns containing identical information.

## Step 3 — Protecting customer privacy

Removed customer names, email addresses, passwords, street addresses and
precise coordinates.

## Step 4 — Standardising column names

Converted column names into Python-friendly lowercase names with
underscores and removed unnecessary whitespace.

## Step 5 — Correcting data types

Converted order dates and shipping dates into proper datetime values.

## Step 6 — Validating numerical values

Verified quantities, prices, discounts, sales calculations and shipping
durations. Retained all 33,784 negative-profit records because losses
are meaningful business observations.

## Result

180,519 rows kept, 53 → 41 columns (18 removed, 6 derived), no missing values, 12 validation checks passed. See [`data_dictionary.csv`](data_dictionary.csv) for every column.

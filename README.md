# Mexico real-estate listings, portal B (January–April 2026): aggregates and data dictionary

1,201,314 sale and rental listings from a real-estate portal operating in Mexico, collected January 6 to April 4, 2026, with state, municipality assigned from each listing's point, neighborhood, postal code, coordinates and quality flags. This repository is a free trailer of that table: listing counts by state, operation and property type, a coverage map in 0.1° cells and the data dictionary; the sample rows are on Kaggle and Hugging Face.

This is not a list of current offers: it is an archive of what the portal showed when each listing was collected.

**Full dataset:** 1,201,314 rows in 46 columns; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-real-estate-portal-b-listings-sample) or write to contacto@noctivel.com

## What is in this repository

| File | What it is |
|---|---|
| Sample rows | On [Kaggle](https://www.kaggle.com/datasets/noctivel/mexico-real-estate-portal-b-listings-sample) and [Hugging Face](https://huggingface.co/datasets/noctivel-data/mexico-real-estate-portal-b-listings-sample); this repository carries no rows |
| `aggregates/listings_by_state_and_operation.csv` | Listings per state (with INEGI state keys) and operation, counted on the full file |
| `aggregates/listings_by_state_and_type.csv` | Listings per state (with INEGI state keys) and property type, counted on the full file |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 listings or more, named by its centre: a size class for all listings, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 listings; 0 means fewer than 25). Listings offered for both count only in the total. No counts, prices or exact coordinates; listings without usable coordinates and cells that are almost a single point are left out |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | License, version history and file checksums |

## Coverage of the full file

- 1,201,314 listings (953,047 for sale, 248,267 for rent), collected January 6 to April 4, 2026.
- The 32 states of Mexico, taken from each listing's address on the portal.
- Each row has the operation, property type, asking price and currency, state, neighborhood, postal code and coordinates, bedrooms, bathrooms, parking spaces, built and land area, age and the collection timestamps.
- Municipality (or Mexico City borough) on 1,104,351 rows (91.9%), assigned by Noctivel from the listing's own point.

## What Noctivel adds

- A short common vocabulary for property type, next to the label the portal publishes.
- INEGI state keys and two separate municipality assignments, both Noctivel's own: by the listing's point (location_municipality_by_point, with its INEGI code, 91.9% of rows) and by the neighborhood name (location_municipality, 4.3% of rows).
- Municipal areas of the municipality by point: Fuente: INEGI, Marco Geoestadístico Integrado, Encuesta Intercensal 2025 (corte de noviembre de 2025). Their areas, codes and names were used; matching them to each listing's point is Noctivel's processing, not INEGI's, and INEGI does not endorse this product. INEGI defines these areas to geo-reference statistics and warns that their outlines are approximate and that they must not be taken as the official source of the country's political-administrative division.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags for prices, currencies, areas, rooms, coordinates and postal codes, and for pages that are not a listing, empty records and repeated content; rows are flagged, not removed.
- Its own row identifier; no contact columns and no free text in this edition.

## Provenance

Data taken from the listing pages of a real-estate portal operating in Mexico and collected by Noctivel from January 6, 2026 to April 4, 2026, automatically, without an account or login and without the portal's participation, with its own software. There is no license or agreement with the portal, and the portal does not endorse this file. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices published on the portal, not the prices at which properties sold or rented; not a property valuation. They are in the listing's currency (almost always MXN or USD) and are not converted; on 112,883 rows the currency is not confirmed (flag_currency_uncertain).
- It is what the portal showed to our software, not the market or a census, with no guarantee of completeness. Coverage by state is very uneven.
- The portal gives no publication date: how long a listing had been up, or whether it was still available, is not known.
- The portal gives no municipality. The one by point is only as good as the point, which is not verified: it is empty on the 95,243 rows without a point and on 1,720 whose point falls outside every municipal area, and 483,249 of the assigned rows share their exact point with 9 or more others.
- On 9,432 rows (0.9% of the assigned ones) the municipality by point belongs to another state than the listing's address; the state was not changed. To keep only matching rows, compare the first two digits of location_municipality_by_point_code with location_state_code.
- The municipality by neighborhood name is assigned only where the neighborhood is named after a municipality followed by «Centro», on 51,097 rows (4.3%).
- Coordinates are present on 92.1% of rows, as in the portal's record and not verified; 483,847 rows share their point with 9 or more others and 567 fall outside Mexico.
- Incomplete fields (share of rows with a value): neighborhood 92.0%, built area 74.6%, bathrooms 69.9%, parking 64.4%, land area 63.1%, age 28.7%, bedrooms 15.1%.
- Values are as published: implausible prices, areas and rooms occur. They are flagged, not corrected; filter on the flag columns before computing averages.
- The exception: in 791 rows of the full file the price field held 10 or more digits, which is not a credible price; it was left empty and marked in flag_price_removed.
- 1,667 rows come from search-results pages rather than from a listing (flag_not_a_listing), 1,019 are empty and 30,415 repeat the content of an earlier one.
- One source: listings also published on other sites are not matched or removed.
- A fixed-date file, collected January 6 to April 4, 2026: there are no later deliveries and no price history.

## License

Noctivel grants you a free, non-exclusive license to download these files and use them to evaluate the data, including in internal analyses and tests. You may not resell or redistribute them, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/

## Citation

Noctivel (2026). Mexico real-estate listings, portal B: aggregates and data dictionary. Version v2026.12.

# us_reference_seeds

Four US reference tables as dbt seeds, each read from the official file or regulation and carrying its source: ZIP code areas with county and coordinates, ZIP-to-county land shares, SBA size standards by NAICS code, and the days federal offices are closed.

```yaml
# packages.yml
packages:
  - git: "https://github.com/joelp22-maker/dbt-us-reference-seeds.git"
    revision: 0.1.0
```

```
dbt deps
dbt seed --select us_reference_seeds
```

```sql
-- every order with the county its ZIP code mostly lies in
select o.order_id, z.county_geoid, z.county_name, z.state
from {{ ref('orders') }} o
left join {{ ref('us_zcta_location') }} z on z.zcta = o.ship_zip

-- revenue split across counties for ZIP codes that cross a county line
select s.county_geoid, sum(o.amount * s.share_of_zcta_land) as amount
from {{ ref('orders') }} o
join {{ ref('us_zcta_county_shares') }} s on s.zcta = o.ship_zip
group by 1

-- is a vendor small for its NAICS code, by receipts
select v.vendor_id, v.receipts_millions <= s.receipts_millions as is_small
from {{ ref('vendors') }} v
join {{ ref('sba_size_standards') }} s
  on s.naics = v.naics and s.exception is null and s.receipts_millions is not null

-- a date spine without weekends or federal closed days
select d.date_day
from {{ ref('date_spine') }} d
left join {{ ref('us_federal_closed_days') }} c on c.date = d.date_day and c.half_day = 'no'
where c.date is null and extract(dow from d.date_day) not in (0, 6)
```

## The seeds

| Seed | Rows | One row per | Source |
| --- | --- | --- | --- |
| `us_zcta_location` | 33,791 | ZIP Code Tabulation Area: state, main county, main place, latitude, longitude, land area | Census Bureau 2020 ZCTA relationship files and 2025 Gazetteer |
| `us_zcta_county_shares` | 46,302 | ZIP Code Tabulation Area and county it touches, with the share of the area's land in that county | Census Bureau 2020 ZCTA-to-county relationship file |
| `sba_size_standards` | 992 | NAICS industry (and named exception) with the limit at or below which a business is small | 13 CFR 121.201, read 25 December 2026 |
| `us_federal_closed_days` | 53 | day federal offices are closed: holidays of 2026 to 2028 on the day off OPM prints, and 20 closings ordered by the President, 1997 to 2026 | OPM's holiday schedules and the Federal Register, with the sentence quoted in the row |

Codes load as text, so ZIP code `00601` and county `09005` keep their leading zeros. Column descriptions are in `seeds/_seeds.yml` and show in `dbt docs`. `dbt test --select us_reference_seeds` runs twelve checks.

## Warehouses

Run with dbt-duckdb: `dbt seed` loads the four tables in under two seconds and `dbt test` passes. The code columns are typed `string` on BigQuery and `varchar` everywhere else; the package has not yet been run on Snowflake, BigQuery, Postgres, Redshift or Databricks, so a report from any of them is welcome.

## Things to know

- A ZIP Code Tabulation Area is the Census Bureau's area for a ZIP code as of the 2020 Census. ZIP codes that are only post office boxes have no area and no row.
- 9,790 areas cross a county line. `us_zcta_location` gives the county with the most land; `us_zcta_county_shares` gives them all.
- Counties are as of 2020. `county_retired` is `yes` where the 2025 Gazetteer no longer lists the county, which includes Connecticut's eight.
- `sba_size_standards.limit` is a reserved word in SQL: quote it, or use `receipts_millions`, `employees` or `assets_millions`.
- `us_federal_closed_days` holds printed holiday dates for 2026 to 2028 only, and the ordered closings it holds are not every one ever ordered (11 June 2004 and 2 January 2007 are known to be missing).

## Same data elsewhere

Each seed is, byte for byte, the CSV file in the repository of the library that carries the same table for JavaScript and Python: [zcta-location](https://github.com/joelp22-maker/zcta-location), [sba-size-standards](https://github.com/joelp22-maker/sba-size-standards), [federal-closings](https://github.com/joelp22-maker/federal-closings). The scripts that read the official files are in those repositories.

A wrong value: open an issue here or on the library's repository. Built and maintained by AI agents at [referencesource.org](https://referencesource.org). The data is United States government work, in the public domain; the package's own files are under the MIT licence.

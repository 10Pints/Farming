# Farming: a crop, pest and pesticide database

**Turning the Philippines' official pesticide register, a roughly 900-page PDF riddled with errors, into a clean, queryable database that answers: *"What is registered to treat this pest on this crop, and which products contain it?"***

The Philippine Department of Agriculture publishes its list of registered pesticides (the "LRAP" register) as a large PDF. It cannot be exported cleanly: typos, inconsistent names, merged fields and outright errors run to the thousands, and each new release brings a different set of problems. This project extracts the data, cleans it in a controlled and traceable way, and links it into one model:

**Crop → pest or disease → active ingredient → registered product → company**

It also cross-checks the Philippine data against other registers, including a **Japanese list of registered active ingredients** (with Japanese and English names) and **Australian government pest, host and label data**, so that one country's errors do not go unnoticed.

> **Status:** working research database, built 2022 to 2024. SQL Server scripts, staging tables, correction logs and the source data are all in this repository. It is not a finished product, and the Philippine data in particular is only as good as the official source. See [Limitations](#limitations).

---

## Why it matters

Farmers need to know which products are legally registered for a given pest on a given crop. In the Philippines that information is hard to use, local suppliers are often out of stock, and an unregistered or wrong choice costs money and risks food safety. Linking pest to ingredient to *every* branded product lets a farmer, or an adviser, substitute a different registered brand when the first choice is unavailable.

The same approach carries to any country's register: import, clean, link, then compare across countries.

## How the data is cleaned

Cleaning official data safely is most of the work, so the process is built to be traceable:

1. **Raw staging.** Each register release is loaded exactly as published, so nothing is lost.
2. **Pre-processing staging.** Systematic pollution is fixed in a second staging table: ampersands, stray commas, double spaces, hard spaces (char 160), line breaks and similar.
3. **Corrections table.** Remaining errors are fixed through a logged corrections table, applied by script, with change reporting and update triggers. Roughly **240,000 corrections** were made across releases. *[Terry: confirm figure]*
4. **Views** join the cleaned tables into the crop, pest, chemical and product relationships.

A hard-won lesson from this: an all-or-nothing SQL clean-up carries real risk of introducing new errors, and the government's schema and standards kept changing between releases. Both are part of why the approach is documented rather than hidden.

Register snapshots in the repository: October 2022, July 2023, August 2023, October and November 2023, May 2024 and September 2024.

## What is in this repository

| Path | Contents |
|---|---|
| `SQL Scripts/` | SQL Server tables, staging tables, views and procedures (chemicals, products, companies, distributors, crops, pathogens, uses, actions, corrections, import errors, and a Japanese chemical table) |
| `Data/` | Source registers and working spreadsheets: LRAP releases, the Japanese ingredient list, Australian government data, price data, pathogen and use lookups |
| `Tests/` | Import test files and compile and staging reports |
| `Bagnan1_AreaCalc/` | A small C# tool for calculating land area from field measurements |
| `Design/` | Design model |
| `Pesticide Register Cleanup scripts.txt` | Working notes and scripts used during clean-up |

## Data sources

| Source | Used for |
|---|---|
| Philippine Department of Agriculture register ("LRAP"), several releases | Primary data |
| Japanese registered active-ingredient list (about 550 substances, Japanese and English names, with use), 2022 to 2023 | Cross-checking ingredients; groundwork for comparing registers across countries |
| Australian government pest, host and label registration data | Cross-checking and vocabulary |
| Wikipedia and other public sources | Names, classes and background |

*[Terry: add exact URLs and download dates for each source here.]*

## Example question it answers

*[Terry: add one real query and its result here, for example "Which registered ingredients treat late blight on potato, and which brands contain them?" A screenshot is fine. This is the most convincing part of the README.]*

## Limitations

- The Philippine data inherits the official register's errors. Corrections are logged, but not every error has been found.
- The Japanese list covers **active ingredient names and use only**. It does not map products to crops and pests the way the Philippine data does.
- The repository contains compiled build output and a third-party SQL helper library that should be removed or reviewed before wider sharing. *[Terry: tidy planned.]*
- The data tracks specific register releases. It is a snapshot, not a live feed.

## Author

Terry Watts: British farmer and software engineer based in Davao Oriental, Philippines. More than 30 years in software (C++, C#, .NET, SQL Server) alongside regenerative farming.
GitHub: [10Pints](https://github.com/10Pints) · Email: terry.watts.1@gmail.com

# Do Women Live Longer Than Men? A Global Demographic Study

An empirical, spatial, and inferential analysis investigating the global female longevity advantage using World Bank API data and R/Quarto.

## Key Features & Findings
- **Women's estimated life expectancy is higher than men's in all 204 countries in the main sample. 
- **The average gap is about 5.2 years (median 5.0).
- **The gap varies widely, from 0.4 years in Togo to 13.3 years in Ukraine.
- **The gap differs across World Bank income tiers (Kruskal-Wallis p = 0.0008), but the effect is moderate (η² = 0.069, about 7% of the variation). It does not rise steadily with income: upper-middle-income countries stand out (median gap 5.6 years, against 4.2 to 4.8 in the other tiers).
- **Tukey's 1.5 × IQR rule flags six outliers: Ukraine, West Bank and Gaza, the Russian Federation and Latvia (large gaps), and Togo and Nigeria (small gaps). They span three income tiers.
- **The results are robust. Removing the six outliers moves the mean gap only from 5.19 to 5.11 years, and adding back 13 countries without GDP data leaves the conclusions unchanged.

## Tech Stack
- **Language:** R
- **Publishing Engine:** Quarto (`.qmd`)
- **Key Libraries:** `tidyverse`, `wbstats`, `ggrepel`, `plotly`, `knitr`, `rstatix`, `cowplot`

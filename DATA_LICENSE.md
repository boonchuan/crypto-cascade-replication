# Data provenance and licensing

**Scope:** historical v1.0 release of *Anatomy of a Crypto Cascade: Minute-Level Evidence from the October 2025 Crash*; reviewed 22 December 2026.

## Provenance and availability

- Underlying market data: Binance public REST API minute klines, January 2024–April 2026. Source endpoints: [spot klines](https://api.binance.com/api/v3/klines), [USD-M futures klines](https://fapi.binance.com/fapi/v1/klines), and [mark-price klines](https://fapi.binance.com/fapi/v1/markPriceKlines).
- Research transformations by Boon Chuan Lim: data cleaning and alignment, event construction, event-level statistics and ranks, sensitivity analysis, bootstrap, VAR/Granger tests, rolling correlations, tables and figures. See the tagged v1.0 replication code for the historical definitions.
- The five original Parquet market-data archives and all twelve original derived outputs have been preserved privately by the author with SHA-256 verification. The raw data archives and the dense minute-level rolling-correlation CSV are not offered for public download.
- Fresh authorized retrieval and local execution of the original tagged code can support replication; revisions to exchange data, software environments and later code definitions can affect results. Exact reproduction of the historical data vintage from a fresh download is not guaranteed. Private preservation is not an offer to supply restricted data.

## Applicable terms and license

- [Binance Market Data Terms](https://www.binance.com/en/about-legal/terms-market-data), version 1.0 dated 4 December 2026, distinguish noncommercial academic research and licensed derivative works from hosting or redistributing market-data datasets and feeds. See especially sections 1.4, 2.4, 3.1–3.4 and 4.1–4.5. Public API access does not establish unrestricted redistribution rights; applicable acquisition-time terms and subsequent use terms must also be considered.
- The retained **static derived research outputs** listed below are licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/) ([legal code](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en)), to the extent the research author has rights to license them. Attribute Binance as the source and Boon Chuan Lim as the research author, link the license and indicate changes where applicable. Commercial use of Binance market data or covered derivatives requires appropriate authorization under the applicable terms.
- Suggested attribution: **Binance public REST API market data; analysis and derived results by Boon Chuan Lim (2026), Anatomy of a Crypto Cascade, v1.0. CC BY-NC-SA 4.0.** If reused with changes, identify the changes. No affiliation with or endorsement by Binance is implied.
- Original replication code: MIT, separately from covered derived research results. No license to redistribute raw market data is granted here. This notice does not license the manuscript, third-party materials, or unpublished data, override applicable source terms, or grant rights held separately by a publisher.

## Public derived attachments (v1.0)

- `appendix_b_grid.csv`
- `appendix_b_table.md`
- `bootstrap_rank_cis.csv`
- `figure4.png`
- `metrics_dd3pct_w30min_sep6h.csv`
- `sol_btc_rolling_corr_summary.csv`
- `table6.md`
- `table7.md`
- `table_support_numbers.txt`
- `var_granger_report.txt`
- `var_irf.png`

The event metrics CSV contains 58 selected-event observations and calculated statistics/ranks, not a continuous market-data series. The rolling-correlation **summary** is retained; the 5,760-row minute-level correlation series is withheld as a precaution against ambiguity in the derivative-feed restrictions.

This notice records the prospective rights and availability review, not a finding about the legality of the July 2026 release or a representation of individual permission or historical clearance. The original release tag and scientific results have not been revised by this availability change.

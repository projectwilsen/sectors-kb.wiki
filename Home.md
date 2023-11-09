
This section focuses on the views that are directly utilized by the front-end application.

# idx_sector_reports
This view contains aggregated companies' information grouped by their respective subsector.
Columns:
* sector: Sector name based on IDX classification
* sub_sector: Subector name based on IDX classification
* slug: Part of the URL that identifies a particular subsector page on [sectors.app](https://sectors.app)
* description: General description of the subsector, including companies with the top market cap
* total_companies: Number of active companies 
* total_market_cap: Sum of market cap across all active companies 
* avg_market_cap: Mean of market cap across all active companies 
* filtered_median_pe: Median of PE across all active companies 
* filtered_weighted_avg_pe: Average of PE across all active companies, weighted by their respective market cap
* min_company_pe: Minimum value of PE across all active companies
* max_company_pe: Maximum value of PE across all active companies
* avg_yoy_q_earnings_growth: Average growth of quarterly earnings (compared against the same quarter last year) across all active companies, weighted by their respective market cap
* avg_yoy_q_revenue_growth: Average growth of quarterly revenue (compared against the same quarter last year) across all active companies, weighted by their respective market cap
* weighted_avg_growth_data: JSON object containing
* top_companies: JSON object containing
* weighted_max_drawdown: The average maximum drawdown (based on the daily closing price) in the last 365 days across all active companies, weighted by their respective market cap
* weighted_rsd_close: The average relative standard deviation of the daily closing price in the last 365 days across all active companies, weighted by their respective market cap
* top_change_companies: JSON object containing the top 5 companies with the highest price change in the last 30 days. Include the companies metadata such as PE, 1-year price change, 1-month price change, company name, symbol, and last closing price.
* quarterly_market_cap: JSON object containing the current ttm (the last 4 quarters) market cap of the subsector, previous ttm (the last 5th to 8th quarters) market cap of the subsector, and average of the current ttm (the last 4 quarters) market cap across all subsectors
* mcap_summary: JSON object containing the market cap change (1-week, 1-year, year-to-date), monthly market cap change in the last 12 months, and performance quantile based on the 1-year market cap change
* historical_valuation: JSON object containing the median PB, PE, PS, and PCF for the current year (mrq value for PV and ttm value for PE, PS, and PCF) and the last 3 years (annualized value)
* estimated_growth_rate: JSON object containing growth rate in percentage (%). In context: last year (2022) and this year(2023). growth_current_year: overall growth this year forecasted value (2023) vs overall growth last year value (2022)
growth_next_year: overall growth next year forecasted value (2024) vs overall growth last year value (2022)
growth_next_five_years: overall growth next five years forecasted value (2027) vs overall growth last year value (2022)
eps_growth_current_year: earning per share this year forecasted value (2023) vs earning per share last year value (2022)
eps_growth_next_year: earning per share next year forecasted value (2024) vs earning per share last year value (2022)
revenue_growth_current_year: revenue this year forecasted value (2023) vs revenue last year value (2022)
revenue_growth_next_year: revenue next year forecasted value (2024) vs revenue last year value (2022)

Notes: Negative PE values are possible because we don't filter companies with negative earnings.

# idx_company_reports

# Functions
* get_idx_market_cap(): Get the total market cap across all active companies in IDX
* get_idx_pe(): Get the weighted avg of PE (weighted by their respective market cap), unweighted avg of PE, and median of PE across all active companies in IDX
* get_idx_resilience(): Get the weighted average of maximum drawdown (weighted by their respective market cap), median of maximum drawdown, weighted average of RSD (weighted by their respective market cap), and median of RSD in the last 365 days across all active companies in IDX. Note: RSD is the relative standard deviation of the daily closing price.
* get_market_cap_rank(in_symbol): Get the market cap rank of the input company across all active companies in IDX. Example arg symbol: 'BBCA.JK' 
* get_peers_company(p_symbol, p_classification_level): Get financial information about the peer companies in the same classification level as the input company. Only the top 9 companies with the highest market cap and the input company are returned. Example arg symbol: 'BBCA.JK', option for arg classification_level: 'industry', 'sub_industry', 'sector', and 'sub_sector'
* get_peers_pb(p_symbol): Get the minimum, maximum, q1, median and q3 of PB across all active companies in the same subsector as the input company. Example arg symbol: 'BBCA.JK' 
* get_peers_pe(p_symbol): Get the minimum, maximum, q1, median and q3 of PE across all active companies in the same subsector as the input company. Example arg symbol: 'BBCA.JK' 
* get_peers_ps(p_symbol): Get the minimum, maximum, q1, median and q3 of PS across all active companies in the same subsector as the input company. Example arg symbol: 'BBCA.JK' 

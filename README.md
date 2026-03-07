# Production-grade Equity/ETF/Crypto Markets Screening Engine - Architectural Design

## Overview
Core architecture of equity, ETF and cryptocurrency markets screening processes, developed in Matlab (2018-2020).

- **Scope**:
	- advanced equity and cryptocurrency markets screening for discretionary swing/position trading (detection of opportunities as entry signals)
    - covered equity markets:
 		- Asia: Australia (ASX), Singapore (SGX), Hong-Kong (HKEX)
		- Europe/United-Kingdom: Belgium-France-Netherlands-Italy-Portugal (EURONEXT), Germany (XETRA), Spain (MSE), Switzerland (EBS), Norway (OSB), Sweden (NASDAQOMXNORDIC), United-Kingdom (LSE)
		- North America: United States (NASDAQ, OTCBB, NYSE, AMEX), Canada (TSX, TSV)
	- covered ETF market: AMEX
	- covered crypto exchanges: Binance, Bybit, Kraken, Bitfinex (flexible)
- **Data Management**:
	- zip files-based storage for end of day market data
	- data quality checks - completeness, consistency, timely delivery
	- price data sources: 
		- equities: eoddata, eodhistoricaldata, alphavantage, yahoo finance, google finance, etc...
		- cryptocurrencies: coinmarketcap, cryptocompare
	- fundamental and ownership data sources: eodhistoricaldata, wall street journal, etc... (including web data scraping)
	- social network data source: x/twitter
- **Market Screening Engine**:
	- flexibility:
		- parameters, strategies and components/features can be activated/controlled from an Excel table
		- flexible structure (for a procedural approach)
		- many configuration and operational options
	- efficiency: parallel computing
	- organization: a well structured architecture
- **Backtesting Engine**:
	- customized charts showing historical prices, entry signals, features scores
    - detection of best listed opportunities automatically checked and reported in Excel (along with the conditions met/not met)
- **Daily Operations**:
	- market screening infrastructure set in production (daily operations)
	- efficiency: parallel computing and scheduled tasks (including for monthly/quarterly maintenance operations)	
	- customized charts showing multi-timeframe price charts with custom/advanced indicators, features scores, company description, ownership information
- **Reporting**:
	- daily signals exported to Excel (where comments and a follow-up label can be added)
	- interactions with swing/position trading journal in Excel

## Structure
```
├── detailed_architexture.md
│
├── 0_main
│   ├── main_operational_daily_v3.m						# main script for daily market screening
│   ├── main_operational_q_1_tickers.m					# update of tickers for public equities (quarterly)
│   ├── main_operational_q_2_stock_prices.m				# update of historical stock prices in database (quarterly)
│   ├── main_operational_q_3_crypto_prices.m			# update of historical cryptocurrency prices in database (quarterly)
│   ├── main_operational_q_4_earnings_cal.m				# update of earnings calendars (quarterly)
│   ├── main_operational_q_5_ownership.m				# update of ownership data (outstanding shares, float; quarterly)
│   ├── main_operational_q_6_surprises.m				# update of earnings per share data for backtesting (quarterly)
│   ├── main_operational_q_7_fund_data.m				# update of fundamental data for backtesting (quarterly)
│   ├── main_operational_q_8_news_data.m				# update of recent news for backtesting (quarterly)
│   ├── main_operational_q_9_others.m					# other updates (quarterly)
│   ├── main_operational_q_10_reporting.m		 		# specific reporting (quarterly/annually)
│   ├── main_operational_find_sectorial_tickers.m	    # find list of all tickers related to a given sector (keywords)
│   └── main_tests_simulations_v3.m						# backtest/simulations to ensure the detection of historical entries (multi-features charts with scoring)
│
├── 1_database
│   ├── 0_db_int_functions								# intermediary/support functions (description available in each file)
│   	 ├── db_add_resolutions.m
│   	 ├── db_convert_dates_w_to_d.m
│   	 ├── db_convert_from_hourly_v3.m
│   	 ├── db_convert_to_monthly.m
│   	 ├── db_convert_to_multiday_v4.m
│   	 ├── db_convert_to_weekly_v3.m
│   	 ├── db_extract_comments_from_ts_struct.m
│   	 ├── db_extract_label_top_sector_from_ts_struct.m
│   	 ├── db_extract_last_data_from_ts_struct.m
│   	 ├── db_extract_markets_from_ts_struct.m
│   	 ├── db_extract_shorter_ts.m
│   	 ├── db_extract_sub_db.m
│   	 ├── db_extract_sub_db_up_to_date.m
│   	 ├── db_extract_tickers_dir_bar_or_pinbar_from_ts_struct_v2.m
│   	 ├── db_extract_tickers_from_ts_struct.m
│   	 ├── db_select_daily_from_weekly_v1.m
│   	 ├── define_folders_DB_extension_source.m
│   	 ├── define_folders_DB_source.m
│   	 ├── define_paths_lists_tickers.m
│   	 ├── int_fct_convert_date_d_to_w.m
│   	 ├── int_fct_convert_ts_units.m
│   	 ├── int_fct_create_tv_lists_v3.m
│   	 ├── int_fct_filter_crypto_exchanges.m
│   	 ├── int_fct_find_closing_price.m
│   	 ├── int_fct_find_current_stop_price.m
│   	 ├── int_fct_find_last_stop_price.m
│   	 ├── int_fct_find_ticker_in_TV_list.m
│   	 ├── int_fct_import_tv_lists_v1.m
│   	 ├── int_folders_init.m
│   	 ├── int_import_exch_rates_v3.m
│   	 ├── int_select_sub_list_tickers.m
│   	 ├── int_select_sub_ts_struct.m
│   	 ├── uniqueRowsCA.m
│   	 └── xml2struct.m
│   ├── 1_db_get_holidays								# retrieve holidays calendar
│   	 └── db_get_market_holidays_calendar.m
│   ├── 1_db_get_tickers								# retrieve tickers
│   	 ├── db_get_tickers_altcoins_coinmarketcap.m
│   	 ├── db_get_tickers_B3_market_v1.m
│   	 ├── db_get_tickers_coinmarketcap_v2.m
│   	 ├── db_get_tickers_cryptocompare_v2.m
│   	 ├── db_get_tickers_DE_market_v2.m
│   	 ├── db_get_tickers_eoddata_v3.m
│   	 ├── db_get_tickers_eodhistdata_v1.m
│   	 ├── db_get_tickers_exchanges_coinmarketcap.m
│   	 ├── db_get_tickers_exchanges_combinations.m
│   	 ├── db_get_tickers_from_markets_coinmarketcap_v1.m
│   	 ├── db_get_tickers_IB.m
│   	 ├── db_get_tickers_LSE_market.m
│   	 ├── db_get_tickers_MLSE_market.m
│   	 ├── db_get_tickers_MSE_market.m
│   	 └── xml2struct.m
│   ├── 2_db_alphavantage								# download end of day historical data (equities)
│   	 ├── db_alphavantage_create_v3.m
│   	 ├── db_alphavantage_extend_v3.m
│   	 ├── get_alphavantage_data.m
│   	 └── f_Alphavantage.m
│   ├── 2_db_coinmarketcap								# download end of day historical data (cryptocurrencies)
│   	 ├── db_coinmarketcap_create_v2.m
│   	 └── get_coinmarketcap_exchange_ids.m
│   ├── 2_db_cryptocompare								# download end of day and intraday historical data (cryptocurrencies)
│   	 └── db_cryptocompare_create_v5.m
│   ├── 2_db_eoddata									# download end of day historical data (equities)
│   	 └── db_eoddata_extend_v5.m
│   ├── 2_db_eodhistdata    							# download end of day historical data (equities)
│   	 ├── db_eodhistdata_extend_v2.m
│   	 ├── db_get_eodhistdata_bulk_data_v1.m
│   	 └── get_eodhistdata_data.m
│   ├── 2_db_google										# download earnings calendar data
│   	 └── db_google_create.m
│   ├── 2_db_twitter									# search and capture stock related related comments/sentiment
│   	 └── db_test_twitter_search.m
│   ├── 2_db_wsj										# download ownership/fundamental data (equities, scraping)
│   	 └── db_wsj_create.m
│   ├── 2_db_yahoo									    # download end of day historical data (equities)
│   	 ├── db_yahoo_create.m
│   	 └── getMarketDataViaYahoo.m
│   ├── 3_db_checks										# data completeness and consistency checks
│   	 ├── db_checks_completeness_earnings_calendar.m
│   	 ├── db_checks_completeness_financials.m
│   	 ├── db_checks_completeness_float.m
│   	 ├── db_checks_completeness_tickers.m
│   	 └── db_compare_ts.m
│   ├── 4_db_fund										# download fundamental data
│   	 ├── db_get_activity_type_eodhistdata_v3.m
│   	 ├── db_get_activity_type_fundamentals_eodhistdata_v3.m
│   	 ├── db_get_activity_type_yahoo_finance.m
│   	 ├── db_get_categories_coinmarketcap.m
│   	 ├── db_get_code_mnemonics_simplywallst.m
│   	 ├── db_get_code_mnemonics_zonebourse.m
│   	 ├── db_get_company_events_yahoo_finance.m
│   	 ├── db_get_company_events_zonebourse_v3.m
│   	 ├── db_get_earnings_calendar_Bloomberg.m
│   	 ├── db_get_earnings_calendar_yahoo_biz_v2.m
│   	 ├── db_get_earnings_zacks.m
│   	 ├── db_get_filings_otcmarkets.m
│   	 ├── db_get_financial_data_finviz.m
│   	 ├── db_get_financial_forecasts_ft.m
│   	 ├── db_get_financials_company_events_simplywallst.m
│   	 ├── db_get_financials_msn.m
│   	 ├── db_get_financials_wsj_v2.m
│   	 ├── db_get_fundamentals_coinmarketcap.m
│   	 ├── db_get_news_aheadsup.m
│   	 ├── db_get_news_reuters.m
│   	 ├── db_get_outstanding_reuters.m
│   	 ├── db_get_ownership_data_ft.m
│   	 ├── db_get_ownership_data_yahoo.m
│   	 ├── db_get_ownership_data_zonebourse.m
│   	 ├── db_get_sec_filings_edgar.m
│   	 ├── int_fct_filter_codes_zonebourse.m
│   	 └── int_fct_merge_earnings_calendars.m
│   ├── 4_db_fundamental_yahoo							# download ownership/fundamental data (equities, scraping)
│   	 ├── db_get_analyst_est_yahoo.m
│   	 ├── db_get_company_events_yahoo.m
│   	 ├── db_get_company_events_yahoo_US.m
│   	 ├── db_get_eps_surprises_yahoo.m
│   	 └── db_get_stock_information.m
│   └── tests
│   	 ├── tests_define_structure_for_given_ref_date.m
│   	 ├── tests_textmining_low_float.m
│   	 └── tests_manual_changes_DB.m
│
├── 2_screeners
│   ├── screener_init.m									# screener initialization
│   ├── screeners_apply_all_v9.m						# main screening engine script
│   ├── screeners_parameters_v7.m						# storage of parameter values for each strategy (activation of strategy components/features from Excel)
│   │
│   ├── int_dynamicDateTicks.m							# dynamic management of dates (multi timeframe)
│   ├── int_fct_align_in_time_v2.m						# ensures time alignment of score matrices across tickers (for displaying the evolution of the number of daily signals)
│   ├── int_fct_disp_results_all_v2.m					# display a summary table of the number of detected signals across markets and strategy names during operations
│   ├── int_fct_generate_summary_results.m				# allows to produce a summary_results_cell_array
│   └── int_fct_short_mat_results.m						# select the rows/tickers of interest (with a signal) from the results matrix
│
├── 3_operations
│   ├── int_fct_oper_trading_v15.m						# script running operational process, called in main_operational_daily_v3.m
│   ├── int_fct_import_screeners_activ_options_v2.m		# script importing strategy definitions/activated features for each strategy from an Excel file
│   ├── int_fct_disp_plots_operational_v13.m			# script generating custom charts (MTF prices and scores) to ensure operations, called in main_operational_daily_v3.m
│   ├── int_fct_update_excel_file_v7.m					# script updating the oper. excel file (detailed daily signals at ticker level), called in  main_operational_daily_v3.m
│   │
│   ├── int_fct_extractfield.m							# field values from structure array
│   ├── int_fct_conv_struct_format.m					# convert the format of a structure
│   ├── int_fct_add_daily_time_series_to_struct.m		# import and adds daily time series to a structure (usable for cryptocurrencies)
│   ├── int_fct_add_ID_time_series_to_struct_v2.m		# import and adds intraday time series to a structure (usable for cryptocurrencies)
│   ├── int_fct_check_nb_application_instances.m		# aims at returning the number of open instances for a given application (e.g. Matlab)
│   ├── int_fct_check_no_other_Matlab_session.m			# check no other Matlab session is open
│   ├── int_fct_check_operational_data_v2.m				# display a warning for tickers with incomplete time series; generate the % of tickers up to date and with positive volume
│   ├── int_fct_discard_covered_tickers.m				# discard tickers in follow up lists that are already in list on hold
│   ├── int_fct_discard_out_of_scope_markets.m			# discard tickers belonging to out of scope markets (useful when a market has not been updated due to data provider issue)
│   ├── int_fct_discard_out_of_scope_screeners.m		# discard tickers related to screeners which are out of scope
│   ├── int_fct_discard_weak_news.m						# discard signals with a weak recent news or showing a price having already captured most of the news
│   ├── int_fct_disp_minimized_figs.m					# make all minimized windows/figures visible
│   ├── int_fct_disp_news.m								# display and select days with a news release
│   ├── int_fct_import_best_hist_tickers.m				# import best historical tickers/signals as reported in Excel template
│   ├── int_fct_import_tickers_bests_v4.m				# import list of saved tickers expected to show high momentum
│   ├── int_fct_import_tickers_crisis_v3.m				# import list of saved tickers expected to show cyclicity in price
│   ├── int_fct_import_tickers_ext_lists_v3.m			# import list of manually listed and saved tickers
│   ├── int_fct_import_tickers_follow_up_v4.m 			# import list of tickers related to opportunities in follow-up (watch list and characterization in Excel)
│   ├── int_fct_import_tickers_on_hold_v3.m				# import list of tickers for which a position has been opened
│   ├── int_fct_import_tickers_TV_lists_v1.m			# import list of tickers saved in TradingView (watch lists)
│   ├── int_fct_order_struct_comps.m					# orders the structure components based on the list of ordered tickers used as inputs
│   ├── int_fct_prev_friday.m							# determine the date of the Friday preceding a current/given date
│   ├── int_fct_prev_market_day.m						# determine the date of the previous market day
│   ├── int_fct_prev_monday.m						 	# determine the date of the Monday preceding a current/given date
│   ├── int_fct_report_nb_ops_v3.m						# create a summary table with number of opportunities per screener and market category
│   ├── int_fct_retrieve_dates_DB_updates_v2.m			# retrieve the dates related to the last DB updates
│   ├── int_fct_retrieve_exch_rate_v3.m					# return the last foreign exchange currency rate for a given market (allows reporting and position sizing)
│   ├── int_fct_retrieve_IB_orders.m					# retrieve the pending orders from Interactive Brokers TWS (API) and  convert structure into cell
│   ├── int_fct_retrieve_scores.m						# add scores to ts_struct based on mat_scores; discard follow-up signals if their resolution doesn't suit
│   ├── int_fct_sort_structs.m							# sort the signals stored in a structure by any score of interest
│   └── int_fct_sum_nb_ops.m							# count the number of signals detected by screener, market category and resolution
│
├── 4_simulations
│   ├── int_fct_backtesting_v4.m						# script running a backtest/simulation process, called in main_tests_simulations_v3.m
│   ├── int_fct_disp_plots_simulations_v5.m				# script generating custom charts (price and multiple features scoring), called in main_tests_simulations_v3.m
│   │
│   ├── sim_predictability_v3.m							# creates a predictability feature usable during operations and adds predictability statistics to signals details
│   ├── study_best_channels.m							# identify and analyze cyclic stocks
│   ├── study_identify_small_caps_cryptos.m				# identify and analyze small cap cryptocurrencies for specific narratives
│   ├── study_liquidity.m								# computes the expected minimal liquidity per day or minute (percentile based on daily data, converted to minute)
│   └── study_volatility.m								# quantifying volatility/noise based on nonparametric or model-based/paramtric estimators
│
├── 5_features
│   ├── market_regime									# set of market regime related features (including scoring)
│   ├── momentum										# set of momentum related features (including scoring)
│   ├── momentum_advanced								# set of momentum related features (advanced, including scoring)
│   ├── volatility										# set of volatility related features (including scoring)
│   ├── volatility_advanced								# set of volatility related features (advanced, including scoring)
│   ├── liquidity										# set of liquidity related features (including scoring)
│   ├── volume											# set of volume related features (including scoring)
│   ├── volume_advanced									# set of volume related features (advanced, including scoring)
│   ├── risk_reward										# risk reward assessment (including scoring)
│   │
│   ├── breakout_patterns								# breakout patterns features depending on chart patterns (including filters/scoring)
│   ├── rebound_patterns								# rebound patterns features depending on chart patterns (including filters/scoring)
│   ├── reversal_patterns								# reversal patterns features depending on chart patterns (including filters/scoring)
│   ├── chart_patterns									# chart patterns features (including filters/scoring)
│   ├── candle_patterns									# candle patterns features (including filters/scoring)
│   │
│   ├── coming/recent_news								# features detecting coming or recent news events
│   ├── earnings_surprise								# feature detecting a recent surprise in earnings
│   ├── float											# feature assessing the company's float (including scoring)
│   ├── growth_sector									# feature categorizing/filtering the company's sector
│   └── historical_period								# feature ensuring a sufficient historical data period (including scoring)
│
├── 6_development_tests
│   ├── money_management.m								# tests around money management
│   ├── parallel_computing.m							# development tests on parallel computing - integrated into operational processes
│   └── financial_toolbox.m								# tests on functions contained in the financial toolbox
│
├── 7_support_functions
│   ├── data_management									# support functions related to data management
│   ├── charts											# support functions related to charts generation
│   ├── parallel_computing								# support functions related to parallel computing
│   ├── getCPUTemperature								# support function assessing the CPU temperature (operational risk management, given parallel computing)
│   └── scraping										# support functions facilitating web data scraping
│
└── 8_analyses
    ├── analysis_anticipate_top_ops.m					# extract/concatenate lists of tickers related to categories of expected high growth companies + charts
    └── analysis_capital_efficiency.m					# analysis of capital efficiency based on capital allocated to swing/position trading positions 
```

## Usages

**Usage 1: daily market screening operations (scheduled tasks and parallel computing)

**Usage 2: R&D and backtests/simulations (custom charts and historical features scoring)

## License


Proprietary







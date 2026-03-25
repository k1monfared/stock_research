# Stock Investment Research Framework

**Status**: 🟡 MVP - Ready to Start | **Mode**: 🤖 Claude Code | **Updated**: 2024-12-16

## Overview

A systematic approach to analyzing companies before investing, combining automated data collection with manual analysis and judgment.

## Project Status

- **Current Stage**: POC Complete, MVP Implementation Ready
- **Next Milestone**: Build Phase 1 automated data collection scripts
- **Documentation**: See `readme.log` for comprehensive 676-line research framework

## Goals

- Automate data collection from APIs (yfinance, SEC EDGAR, Alpha Vantage)
- Structure manual analysis with defined methodology
- Build decision framework for investment evaluation
- Test with Stellantis (STLA) as first example case

## Key Components

1. **Phase 1**: Automated Data Collection (APIs)
2. **Phase 2**: Semi-Automated Data (Scrapers)
3. **Phase 3**: Manual Analysis & Judgment
4. **Phase 4**: Investment Decision Framework
5. **Phase 5**: Ongoing Monitoring

## Tech Stack

- Python 3.9+
- yfinance, sec-edgar-downloader, pandas, sqlite3
- SQLite database with CSV backups
- Jupyter notebooks for analysis
- Plotly/matplotlib for visualization

## Documentation

For detailed implementation plan, methodology, and all phases, see:
- `readme.log` - Complete framework (convert with: `loglog readme.log > readme_full.md`)
- `STATUS.log` - Current project status and progress tracking

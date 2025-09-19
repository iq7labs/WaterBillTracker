# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Baltimore City Water Bill Tracker application - a Streamlit-based web application that scrapes water bill information from the Baltimore City Water payment portal for multiple accounts and stores the data in Google Sheets.

## Commands

### Running the Application
```bash
streamlit run main.py --server.port 5000
```

### Running on Replit
The application is configured to run on Replit's autoscale deployment. Port 5000 is mapped to external port 80.

## Architecture

### Core Components

1. **main.py** - Streamlit application entry point
   - Authentication system using SHA256 hashed passwords
   - Integration with Google Sheets for reading account numbers and writing results
   - Progress tracking and batch processing of water bill accounts
   - Excel export functionality

2. **scraper.py** - BaltimoreWaterScraper class
   - Handles web scraping from pay.baltimorecity.gov/water
   - Session management with appropriate headers
   - CSRF token extraction and form submission
   - Bill information parsing using BeautifulSoup

3. **sheets_handler.py** - GoogleSheetsHandler class
   - Google Sheets API authentication using service account credentials
   - Reads account numbers from specified spreadsheet ranges
   - Exports scraped data back to Google Sheets
   - Requires GOOGLE_CREDENTIALS environment variable with service account JSON

### Authentication Flow
The app uses a simple username/password system with SHA256 hashing. Credentials are hardcoded in main.py.

### Data Flow
1. User authenticates through Streamlit interface
2. Account numbers are read from Google Sheet (Column B)
3. For each account, the scraper fetches bill information from Baltimore City website
4. Results are displayed in Streamlit and can be:
   - Saved back to the same Google Sheet
   - Downloaded as Excel file

### Google Sheets Integration
- Spreadsheet ID: `1yFqPWBMOAOm3O_Nr8tHcrnxfV7lccpCyDhQoJ_C5pKY`
- Account numbers range: `Sheet1!B2:B`
- Results export range: `Sheet1!B1:M[n]` where n = number of results + 1

### Key Dependencies
- streamlit - Web application framework
- beautifulsoup4 - HTML parsing for web scraping
- google-api-python-client - Google Sheets API integration
- pandas - Data manipulation and Excel export
- openpyxl - Excel file generation
- pytz - Timezone handling for timestamps

### Environment Requirements
- Python 3.11+
- GOOGLE_CREDENTIALS environment variable containing service account JSON for Google Sheets API access
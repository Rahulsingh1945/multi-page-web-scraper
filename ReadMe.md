# Quotes Pagination Scraper

A Python web scraping project that extracts quotes from multiple pages of the Quotes to Scrape website using Requests and BeautifulSoup.

## Features

- Scrapes data from all available pages
- Handles pagination automatically
- Extracts:
  - Quote
  - Author
- Collects a total of **101 quotes**
- Saves the data into a CSV file

## Technologies Used

- Python
- Requests
- BeautifulSoup4
- CSV

## Project Structure

```
quotes-pagination-scraper/
│── 5page.ipynb
│── quotes.csv
└── README.md
```

## Installation

```bash
pip install requests beautifulsoup4
```

## Run the Project

```bash
python scraper.py
```

or run the notebook:

```
5page.ipynb
```

## Output

Example:

| Quote | Author |
|-------|--------|
| "The world as we have created it..." | Albert Einstein |
| "It is our choices..." | J.K. Rowling |

**Total Quotes Scraped:** 101

## Skills Demonstrated

- Web Scraping
- HTML Parsing
- Pagination Handling
- Data Extraction
- CSV Export
- Python Automation

## Future Improvements

- Export to JSON
- Add retry mechanism
- Add logging
- Scrape quote tags
- Use concurrent requests for larger websites
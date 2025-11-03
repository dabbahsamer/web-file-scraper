# web-file-scraper
Python script to extract and download files from websites

A simple Python script to scan a web page, extract all links to downloadable files (such as .jpg, .png, .pdf, .docx, .zip), and download them automatically.

### Features
- Extracts all internal links from a given URL.
- Filters and downloads only supported file types.
- Uses BeautifulSoup, `requests`, and `urllib` for clean scraping.
- Handles basic connection errors and invalid URLs.

### Requirements
- Python 3.x
- `requests`
- `beautifulsoup4`

### How to Use
```bash
python file_downloader.py

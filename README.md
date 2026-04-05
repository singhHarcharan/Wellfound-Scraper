# Wellfound Scraper

A Python-based scraper for the Wellfound (formerly AngelList) job board that automates login and fetches job listings through API requests.

## Features

- Automated login with session persistence
- Job search with customizable filters
- Infinite scroll handling for multiple pages
- Captcha detection and handling
- Cookie-based authentication for subsequent runs

## Prerequisites

- Python 3.7+
- Chrome browser installed
- Wellfound account with complete profile

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jwc20/wellfound-scraper.git
cd wellfound-scraper
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Environment Configuration

Create a `.env` file in the root directory:

```env
EMAIL=your_wellfound_email
PASSWORD=your_wellfound_password
```

### 4. Complete Your Wellfound Profile

Before running the scraper, ensure your Wellfound profile is complete to avoid interruptions:

![Missing Info Example](missing_info.png)

## Project Structure

```
wellfound-scraper/
├── wellfound/
│   ├── __init__.py          # Main Wellfound class
│   ├── login.py             # Login functionality
│   ├── companies.py         # Job search and data extraction
│   └── utils.py             # Utility functions
├── example.py               # Usage example
├── requirements.txt         # Python dependencies
├── .env                     # Environment variables (create this)
└── README.md               # This file
```

## Usage

### Basic Usage

```python
import wellfound
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Initialize client
email = os.getenv("EMAIL")
password = os.getenv("PASSWORD")

client = wellfound.Wellfound(email=email, password=password)

# Login (automatically checks if already logged in)
client.login(email=email, password=password)

# Get companies/job listings
client.get_companies(query=[])
```

### Running the Example

```bash
python example.py
```

## Project Flow

1. **Initialization**: The `Wellfound` class initializes a Chrome WebDriver with persistent user data directory for cookie storage.

2. **Login Process**:
   - Checks if user is already logged in by navigating to jobs page
   - If not logged in, performs automated login
   - Handles captcha detection when required
   - Saves session cookies for future runs

3. **Job Search**:
   - Makes GraphQL API requests to Wellfound's endpoint
   - Supports customizable search filters (location, role, skills, etc.)
   - Handles infinite scroll pagination
   - Extracts job data into structured format

4. **Data Storage**:
   - Job listings are saved as JSON files with timestamps
   - Uses namedtuples for structured data representation

## API Configuration

The scraper uses Wellfound's GraphQL endpoint with customizable filter parameters:

- **Location**: Filter by geographic location
- **Remote**: Remote/hybrid work preferences
- **Role**: Job role categories
- **Skills**: Required technical skills
- **Experience**: Years of experience range
- **Keywords**: Search terms and exclusions
- **Salary/Equity**: Compensation ranges

## Development Status

See [Todo.md](Todo.md) for current development progress and planned features.

## Troubleshooting

### Common Issues

1. **Profile Incomplete**: Ensure all required profile fields are filled out on Wellfound
2. **Captcha**: If captcha appears, the script will pause - complete it manually in the browser
3. **Chrome Driver**: The script uses automatic driver management, but ensure Chrome is installed
4. **Session Expiration**: If login fails, delete the `chrome-data` directory and retry

### Logging

The scraper provides console output for:
- Login status
- Captcha detection
- Job search progress
- Data extraction results

## Dependencies

- `selenium` - Web browser automation
- `undetected-chromedriver` - Anti-detection Chrome driver
- `python-dotenv` - Environment variable management
- `requests` - HTTP requests
- `beautifulsoup4` - HTML parsing
- `pandas` - Data manipulation
- `pprintpp` - Enhanced pretty printing

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is for educational purposes. Use responsibly and in accordance with Wellfound's terms of service.

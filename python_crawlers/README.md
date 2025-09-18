# Hacking-Lab-Project-Crawling-The-Web

# Python-Stealth Crawlers

Contains a Playwright-based crawler that aims to achieve 10-12 crawls per second, but also includes a separate, stealth crawler that can bypass some anti-bot measures.

Currently, the three different crawler exist for testing purposes. The main crawler implementation is located in:
`stealth_crawler.py`
## Installation
1. Clone the repository:
   ```bash
   git clone <url>
2. Navigate to the project directory:
   ```bash
   cd Hacking-Lab-Project-Crawling-The-Web/python_crawlers
   ```
3. Install the required dependencies:
   ```bash
    pip install playwright
    playwright install
    pip install camoufox
    pip install browserforge
    ```
4. Run the crawler with the specified mode:
   ```bash
   python3 stealth_crawler.py <mode>
   ```
## Usage
Currently, the crawler is set to crawl a list of URLs defined in `url1.txt`. You can modify this file to add or remove URLs as needed.

Additionally you can change the file itself from the code to add your own URLs or modify the crawling logic. The crawler will automatically read from this file and start crawling the specified URLs.

Additionally, you can adjust the number of threads, timeouts and concurrency settings in the `stealth_crawler.py` file to suit your requirements.

Modes include:
- 'wordpress': Crawls for WordPress sites, saves plugins and themes.
- 'csp': Crawls sites for Content Security Policy vulnerablilites.
- 'jssearch': Crawls sites for a specific JavaScript keyword.
- 'apache': Crawls sites for Apache server information.

Lastly, there is also an XSS crawler that was not deployed at scale, residing at "new_xss_crawler.py". It was not used for excessive crawling
due to the possibility of causing Stored XSS. This crawler could be run in combination with the "csp" crawler to only test websites that have a higher
chance of being prone to XSS. However, the crawler must only be used responsibly, as otherwise it could harm:
- Request authorization
- JavaScript must be a simple "console.log"
- Use an identifiable User-Agent
- Only crawl websites where the owner is known (look for security.txt)
- If a vulnerability is found, it must be responsibly disclosed.
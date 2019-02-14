# Style guide for logging data
## Nomenclature 
[crawler name] = the name of the crawler, designated by it's developer. `<br>`
[timestamp] = The timestamp used know when a lambda executes (on server time) to measure how fast a given lambda executes. Current timezone is Eastern Standard because we will be located in North Virginia.
[UID] = UID that is stored in the database that we use to target websites, but not specific URLs
[success]/[fail] = A success or fail message to be displayed to indicate if a given task succeeded.
[Target URL] = the targeted URL identified by the crawler as a URL for scraping.
[scraper name] = the name of the scraper, designated by it's developer.


## Crawler Logging Style

1. Upon starting the crawler. "Starting [crawler name] crawler; [timestamp]"
2. Attempting to open an URL. "Opening [UID]; [success]/[fail]"
3. Upon finding a valid link. "Found Link [Target URL] @ [UID]"
4. When the crawler is finished. "Closing [crawler name] crawler; [timestamp]"

## Scraper Logging Style

1. Upon starting the scraper. "Starting [scraper name] scraper; [timestamp]"
2. Attempting to open an URL. "Connecting [Target URL]; [success]/[fail]"
3. Scraping a target URL. "Scraping Finished [Target URL]; [success]/[fail]"
4. Number of URLs left in queue. "[# of URLs] remain"
5. When the scraper is finished. "Closing [scraper name]; [timestamp]"
# Browser Crawler -
My task was to create a crawler that will scrape a website for useful information
### Dependencies -
Python - https://www.python.org/downloads/  
Pip - https://pip.pypa.io/en/stable/installing/  
Beautiful Soup 4 - https://www.crummy.com/software/BeautifulSoup/

### How it works
The URL :"https://www.eventbrite.com/d/wa--seattle/disability/?page=1" is used in conjunction with beautifulsoup to parse the html on the page. Once soup has been made it will look for additional links to crawl to for scraping. Each page is scanned looking for a Title, Description, Location, Price, and Date. Other links that are not relevant are ignored once it is determined so.

### Running the crawler
Make sure beautiful soup is installed before running.
Once done just simply navigate to WebCrawler/browserCrawler and select browserCrawler.py
A terminal should open and you will see printed messages indicating the queue, the link that is being stored, and if its being ignored.

### Example of output
Following is the JSON generated -
```
{
    "Disabilities Rock!": {
        "Title": "Disabilities Rock!",
        "Date": "Wed, February 6, 2019",
        "Location": " Expedia Group 645 Elliott Avenue West  #200  Seattle, WA 98119  ",
        "Description": "None",
        "Price": "Free"
    },
    "Disability is an Asset: An Evening with Haben Girma": {
        "Title": "Disability is an Asset: An Evening with Haben Girma",
        "Date": "Wed, February 13, 2019",
        "Location": " The Lyceum @ The Husky Union Building 4001 East Stevens Way Northeast  The Lyceum  Seattle, WA 98195  ",
        "Description": "None",
        "Price": "Free"
    },
    "A Wake For The Seattle Viaduct": {
        "Title": "A Wake For The Seattle Viaduct",
        "Date": "Wed, January 23, 2019",
        "Location": " Cafe Nordo (The Knife Room) 103 S Main St  Seattle, WA 98104  ",
        "Description": "In early January, the Seattle viaduct will close for the last time. In February, the wrecking ball 
                        will turn this beloved (or hated) structure to dust. Perhaps you drove on it every day to get back 
                        and forth from work. Perhaps you ran on it during the Rock n\u2019 Roll Marathon, or used it every 
                        time you went to a Mariners game.",
        "Price": "Free"
    },
    "All About ABLE!": {
        "Title": "All About ABLE!",
        "Date": "Fri, February 22, 2019",
        "Location": " Northwest ADA Center 6912 220th Street Southwest  Suite 105  Mountlake Terrace, WA 98043  ",
        "Description": "None",
        "Price": "Free"
    },
    "2019 Transition Workshop: Substance Abuse in Vulnerable Populations": {
        "Title": "2019 Transition Workshop: Substance Abuse in Vulnerable Populations",
        "Date": "Thu, May 9, 2019",
        "Location": " Skagit Valley College- Angst Hall 2405 E. College Way  Mount Vernon, WA 98273  ",
        "Description": "None",
        "Price": "Free"
    },
    "DSSC Winter Meeting 2019": {
        "Title": "DSSC Winter Meeting 2019",
        "Date": "Thu, Jan 31, 2019, 9:00 AM \u2013",
        "Location": " South Puget Sound Community 4220 6th Avenue Southeast  Lacey, WA 98503  ",
        "Description": "None",
        "Price": "$70"
    }
    ...
}
```

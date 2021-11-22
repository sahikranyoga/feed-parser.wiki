### Requirements
#### Functional
1. Newsfeed is generated based on the feed items collected by parsing RSS feeds, research websites (these are known webpages).
2. The feed items have to be unique and system should eliminate any duplicates
3. Feeds contain only text at this point and are ranked based on relevance (ex: majority search on existence of multiple keywords), users signals (likes, comments, shares... in social networking), recent and administrator inputs on priority keywords
4. System should be able to post the top feed items on an FB page periodically (as configured)

#### Technical
1. Should respect social politeness when crawling the webpages & RSS when collecting feeds
2. Scalable to handle large number of input websites and pages for crawling and parsing
3. Performant and extensible to add different parsers in future 

### Capacity Estimation
Based on assumptions, we could estimate as follows:
At a high level system has to crawl, parse and then analyze to eliminate duplicate staged feeds to filter unique feed items to be stored.
And these feeds should be ranked for the notification service to post them periodically on FB page...
 * Number of RSS feed webpages to be crawled & parsed per month = 1 Million
 * Number of research webpages (known) to be crawled & parsed per month = 1 Million
 * Number of general webpages / month = 1 Million
 * 3M / (4 weeks * 7 days * 24 hours * 3600 seconds) = ~1 page/second

#### Storage
 * Average RSS/HTML pagesize = 100KB
 * File Storage estimate = 3M * 100KB = 300 GB/month
 * Assuming there will be 1 M unique feed items and each feed item is of 1 KB size, the database estimates per month = 1 KB * 1 M = 1 GB/month

### Highlevel APIs
* Internal APIs
```java
  fetchAndSaveUrlAsFileObjects()
  parseByType(String filePath, ParserType parserType)
  filterUniqueFeeds(List<FeedItems> feedItems)
  storeFeeds(List<FeedItems> feedItems)
```
* External APIs
```
  getUserFeed(api_dev_key, userId, since, numberOfItemsToReturn)
  notify()
```

### System Design and architecture

### Component design

### Database design

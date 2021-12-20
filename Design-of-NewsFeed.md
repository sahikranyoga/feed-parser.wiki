A news feed app fetches data from various sources such as RSS feeds, search engines, medical research and alternative science research websites related to Yoga and present in an app or post it on social networking apps such as Facebook... on a schedule basis.

### Requirements
#### Functional
1. Newsfeed is generated based on the feed items collected by parsing RSS feeds, research websites (these are known webpages).
2. The URLs to the RSS feed and research websites are provided by admin user
3. The feed items have to be unique and system should not contain duplicates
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

The customer needs at this point are still evolving and an Evolutionary Architecture is more appropriate to build a POC with initial assumptions to see if the solutions solves the basic intent and purpose.

Based on the highlevel understanding, Following are the types of web pages that our parser should be able to parse for feed items:

1. Identified or Known web pages
2. RSS feed pages (structured XML to a schema)

 * feed-url-dispatcher: dispatches the urls and stores the files into an object store. Sends a message to a queue for each file object
 * feed-parser: for every message posted by url dispatcher, parses the files and retrieves feed items by the type of file. Stages these feed items for further processing in a data store
 * feed-analyser: Eliminates the duplicate feed items from the stage database and stores the uniquely identified items into a persistent store. Also applies importance factor for each item based on ranking.
 * feed-generation: Generated the feed 
* feed-publisher: Publishes the feed picking the top items from the cache to configured destinations such as FB page...

#### Logical Design Diagrams
![Feed Generation](https://github.com/sahikranyoga/feed-parser/blob/master/Feed-generation.png)
![Feed Notification](https://github.com/sahikranyoga/feed-parser/blob/master/Feed-notification.png)
### Component design



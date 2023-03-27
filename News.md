The news functionality in our application displays articles related to Business and Stocks to help users predict if certain stocks will rise/fall in value.

Example: A user is trying to decide whether to invest in Air Canada, but then reads a news article stating that Air Canada is going bankrupt. As a result, the user does not invest in Air Canada and prevents a loss from occurring.

## Visualization
![](https://github.com/christianbookout/SENG-371-Project/blob/main/NewsImplementation.png)


## Implementation

Using the articles source file [articles.json](../blob/main/website/api/articles.json), which was created by making multiple requests to https://newsapi.org/ and combining the results. News articles are displayed by using functions and logic seen in [articles.py](../blob/main/website/api/articles.py), and then formatted in [NewsArticle.jsx](../blob/main/website/src/components/News/NewsArticle.jsx) and [NewsData.jsx](../blob/main/website/src/components/News/NewsData.jsx).

Calls to retrieve articles are done by using our [API](https://github.com/christianbookout/SENG-371-Project/wiki/API) and using the `/getArticles` request call.
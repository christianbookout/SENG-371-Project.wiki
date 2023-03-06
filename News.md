The news functionality in our application displays articles related to Business and Stocks to help users predict if certain stocks will rise/fall in value.

![](https://cdn.discordapp.com/attachments/661769665743421453/1082172180592332870/image.png)

## Implementation

Using the articles source file * [articles.json](./website/api/articles.json), which was created by making multiple requests to https://newsapi.org/ and combining the results, news articles are displayed by using functions and logic seen in * [get_articles.py](./website/api/get_articles.py), and then formatted in * [NewsArticle.jsx](./website/src/components/Article.jsx) and * [NewsData.jsx](./website/src/components/NewsData.jsx)

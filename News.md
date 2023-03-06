The news functionality in our application displays articles related to Business and Stocks to help users predict if certain stocks will rise/fall in value.

![](https://cdn.discordapp.com/attachments/661769665743421453/1082172180592332870/image.png)

## Implementation

Using the articles source file [articles.json](../blob/main/website/api/articles.json), which was created by making multiple requests to https://newsapi.org/ and combining the results. News articles are displayed by using functions and logic seen in [get_articles.py](../blob/main/website/api/get_articles.py), and then formatted in [NewsArticle.jsx](../blob/main/website/src/components/NewsArticle.jsx) and [NewsData.jsx](../blob/main/website/src/components/NewsData.jsx).

Note: News Articles may not display properly on the public hosted website as of right now, but they work if you pull the repository and run the code on the GitHub page.

For Milestone 3, News articles will be acquired by sending requests to the [SQL Server](https://github.com/christianbookout/SENG-371-Project/wiki/MySQL-Database). 
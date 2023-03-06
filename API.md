The news application has an internal API for integration with any stored information including JSON files and any data in the [MySQL database](https://github.com/christianbookout/SENG-371-Project/wiki/MySQL-Database).

## All requests

* GET request: `/getArticles`
    * Get a list of every article stored in the database. For integration with the News tab on the website.
    * Accepts an input of `?number=#` where the number represents how many articles to grab. Using this setting will grab random articles from the list of all articles.

## Files

The folder containing the API can be found [here](https://github.com/christianbookout/SENG-371-Project/tree/main/website/api)

The main API can be found [here](https://github.com/christianbookout/SENG-371-Project/blob/main/website/api/api.py). 
This is where the RESTful API exists, with all requests exposed. 

## Testing

Every request in the API is tested in [the `test` directory](https://github.com/christianbookout/SENG-371-Project/tree/main/website/api/test). To learn more about how the tests are run, view [the CI/CD page](https://github.com/christianbookout/SENG-371-Project/wiki/CI-CD).



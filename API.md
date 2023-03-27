The news application has an internal API for integration with any stored information including JSON files and any data in the [MySQL database](https://github.com/christianbookout/SENG-371-Project/wiki/MySQL-Database).

## External

This website uses the [Finnhub](https://finnhub.io) API for all stock market information. The free tier provides live data (15 minutes delayed) about specific stocks, price history, company information, and more at a rate of 60 calls per minute. The API documentation can be found [here](https://finnhub.io/docs/api). For this website we use Finnhub to get the stock candles for the charts, company information (name) and the daily price data.

## Internal

Internally, we wrote a Flask server to function as an API which interfaces with our database.

* GET: `/`
    * Get the home message: "Welcome to the News API!"

* `GET`: `/getArticles`
    * Get a list of every article stored in the database. For integration with the News tab on the website.
    * Accepts an input of `?number=#` where the number represents how many articles to grab. Using this setting will grab random articles from the list of all articles

* `POST`: `/buyStock`
    * Inserts a stock quantity and price into the database and subtracts the price * quantity from the user's balance.
    * Example input:
      ```json
      { "ticker": "AAPL",
        "userId": 1,
        "price": 12.3,
        "quantity": 5
      }
      ```

* `POST`: `/sellStock`
    * Removes a stock quantity from the database and adds the price * quantity to the user's balance.
    * Example input:
      ```json
      { "ticker": "AAPL",
        "userId": 1,
        "price": 13.2,
        "quantity": 4
      }
      ```

* `POST`: `/createUser`
    * Creates a new user, which can then be logged into.
    * Example input:
      ```json
      { "fullname": "User Name",
        "email": "useremail@gmail.com",
        "password": "hashed password",
        "balance": 25000
      }
      ```

* `POST`: `/login`
    * Attempt to login as a user. If the user does not exist or the password hash does not match the stored hash, it will fail. Otherwise, it returns the user's credentials, their balance, and a list of their stocks.
    * Example input:
      ```json
      { "email": "useremail@gmail.com",
        "password": "password hash"
      }
      ```

* `PATCH`: `/updateBalance`
    * Change the balance of a user in the database
    * Example input:
      ```json
      { "email": "useremail@gmail.com",
        "balance": 25000
      }
      ```

## Files

The folder containing the API can be found [here](https://github.com/christianbookout/SENG-371-Project/tree/main/website/api)

The main API can be found [here](https://github.com/christianbookout/SENG-371-Project/blob/main/website/api/api.py). 
This is where the API is set up, with Flask Blueprints to link to the routes in other files. The three different files containing API routes are the [investment API](https://github.com/christianbookout/SENG-371-Project/blob/main/website/api/investments.py), the [user API](https://github.com/christianbookout/SENG-371-Project/blob/main/website/api/users.py), and the [article API](https://github.com/christianbookout/SENG-371-Project/blob/main/website/api/articles.py).

## Testing

The Flask API is tested in [the `test` directory](https://github.com/christianbookout/SENG-371-Project/tree/main/website/api/test). To learn more about how the tests are run, view [the CI/CD page](https://github.com/christianbookout/SENG-371-Project/wiki/CI-CD).



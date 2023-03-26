Our website will use an SQL Database for storing all user information, such as login credentials, balances, and stocks that they hold.
Currently, this SQL database has been configured and is hosted by one of our team members and is functional for our web application.

## Integration within the application
Using the [FinnHub API](https://github.com/christianbookout/SENG-371-Project/wiki/API) for real-time stock data, when a user purchases a stock in our web application, that stock will be added to their portfolio and stored using our SQL server. This allows users to be able to keep the same stocks upon logging in and out of our web application, as stocks will be attached to their accounts.

## Schema 

![Visual Representation of our Database Schema](https://cdn.discordapp.com/attachments/1062143818700443689/1088340350948626442/image.png)

## Example code call to our SQL Database 
```python
def create_user(request):
    name = request.json.get("fullname")
    email = request.json['email'] 
    password = request.json['password']
    date = date.today()
    user = get_user(email)
    query = f"INSERT INTO Users(fullname, email, password, balance, created_at) VALUES ('{name}', '{email}', '{password}', 25000, '{date}');"
    args = (name, email, password, date)
    send_query(db, query, args)
    return user
```
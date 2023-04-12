This section walks through the functionality of the web app and showcases the associated UI at each step.

# Sign up / Log in

When the website is first visited, the user is met with the homepage:

![Login](https://user-images.githubusercontent.com/78236293/227835487-165a0845-6357-4f7f-8dc6-2a48a6cec5bb.jpg)

If the user already has an account, they can simply enter their email and password to login. If it's a new user, they can click the Register link which takes them to the register page:

![Register](https://user-images.githubusercontent.com/78236293/227835761-71ba672c-c19a-4a7b-9b2b-de1bd40f1445.jpg)

Once an email and password is entered and submitted here, a new user will be created with a $25000 balance and they will be taken to the main website.

# Buying and selling stocks

The list of stocks that a user owns can be seen on the sell page as seen below. The user has the option to view more info on the stock, or click the sell button to sell some or all of their stock.

![Sell Page](https://user-images.githubusercontent.com/78236293/227836115-edc2541e-7c92-482c-b37e-f6c61b921242.jpg)

When a user clicks the sell button, they are presented with a form. The form has an input for quantity they wish to sell, and displays useful information for the user such as their current balance, how much they would make from the sale, and what their new balance would be:
 
![Sell Form](https://user-images.githubusercontent.com/78236293/227836414-6f7b1752-3854-4a7b-a082-049f24304c83.jpg)

Once the user clicks sell, the stock is removed from their account and their balance is updated.

![Sell2](https://user-images.githubusercontent.com/78236293/227836815-9810747b-d9a8-4abf-9310-4cfd385198cc.jpg)

On the buy page, the user is initially given a search bar to look up stocks by ticker symbol

![Empty Buy](https://user-images.githubusercontent.com/78236293/227836942-0bb8b836-ff25-48d0-b765-0ee99e490cf6.jpg)

The search bar has proper error handling, showing a loading screen and an appropriate error message when the ticker symbol doesn't match a stock, it also informs the user that only stocks on the NASDAQ (American) stock index are displayed:

![NotFound](https://user-images.githubusercontent.com/80449323/231420968-10c58501-ce47-4528-97fe-c82784811fcc.png)


When a ticker symbol is entered, lots of information including daily high, low, and current price are shown for the stock graph. A stock graph is included as well, where the user can see daily, weekly, monthly, or yearly view for a certain stock.

 
<img width="1497" alt="Screen_Shot_2023-03-26_at_11 43 57_PM" src="https://user-images.githubusercontent.com/80449323/227862235-24300230-6b9f-4bbe-8b75-23a2d7880797.png">

When the user clicks to buy a stock, they are presented with a form similar to the sell form , showing them information about their current and potential new balance. When the user clicks buy, their stocks and balance are updated.

![Buy Form](https://user-images.githubusercontent.com/78236293/227837327-fcb17925-000e-4546-8b86-6e7885e3b4a6.jpg)

# Analytics

The analytics tab shows information about a user's past trades.

![Analytics](https://user-images.githubusercontent.com/80449323/231420366-3fea090a-bb6e-488f-b72b-73611648bbc6.jpg)

Here it displays a user's trade history, including their best and worst trades.

# News

There is also a news feature, where the user can see business related news that they might want to consider when buying or selling stocks. The news also has a date added to it so the user can be sure that the info they're looking at is relevant to their investing.

![News](https://user-images.githubusercontent.com/78236293/227837657-222ef5b7-4a68-4490-8159-63d3549b4d10.jpg)

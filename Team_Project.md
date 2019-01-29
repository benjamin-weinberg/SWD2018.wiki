# Fall 2018 Group Project
[Home](home)

### Problem Statement

The goal of this project is to implement a multi-user e-commerce (prototype) service in Java.  The platform should provide an engaging user experience. You may want to differentiate your platform from other teams (remember,this is a competition) by providing an interactive marketplace experience(Think Etsy, Amazon, etc).This is a prototype because it will be built as a stand-alone system (it does not need to run in a web browser).This problem statement is purposefully open-ended. The primary focus of your efforts is to make a platform that is compelling for your classmates to utilize.  You should impress the judges of this competitive coding competition by demonstrating use of a wide range of software design features in your application.

Minimum Specifications:
1. A server component that facilitates interactions between clients in the marketplace.
2. The server must provide support for at least four users, with at least one buyer.
3. Clients must connect to the server and be able to view items for sale without requiring registration.
4. A client can register as seller and/or buyer, and log-in to be able to sell/purchase items (participate in transactions)
5. Multiple simultaneous client-server interactions must be supported.
6. Sellers/Buyers must have unique identifiers (creating user accounts is mandatory).
7. Transactions (e.g., sales and purchases) should be recorded by the server.

### Developer Documentation

Introduction:

The shopping program works using several classes. There are two classes for the Client: one class has all the necessary methods to properly interact with the server, and the other simply creates a client object and passes in the IP address of the server to be used for connections. The server also has two classes which serve a similar purpose to the client classes. Both the server and client use objects from the “Product” class, but only the server uses the “Database” class. The “Product” class makes products and has methods to get information about the product. The “Database” class has methods to interact with the database which contains all of the information including users, passwords, and products.

Product Class:

The product class has a single constructor that takes in the necessary information to describe a product. The constructor parameters to make a product are strings representing a product ID, product name, price, description, and the name of the seller. These values that are passed in to the constructor initialize the final variables that define the product. Once a product is made, the following methods can be used: getId, getName, getPrice, getDescription, getSeller, and convertToAppend.

`getId` - This method returns the stored ID number of the product.

`getName` - This method returns the stored name of the product.

`getPrice` - This method returns the stored price of the product.

`getDescription` This method returns the stored description of the product.

`getSeller` - This method will return the name of the seller who is selling the product.

###### Client Class:

The client class has a single constructor that takes in the IP address of the server as a parameter. The IP address is stored as a global variable to be used to connect to the server. All three GUI frames are initialized in the constructor, but only the login frame gets set up. The only frame that is set visible first is the login frame to make the user decide whether they would like to create an account, login, or simply browse the shopping server as a guest. The following methods are used to operate the client.

`actionPerformed` - When an action is performed, this method is called and the event source is then checked to see if the action performed was on the text area for entering information for a product to be sold. The next step is ensuring that the information entered is all valid before the product information is pushed to the server to deal with. A message is displayed for the user saying the item has been placed on the market and the text area is changed to not being editable anymore.

`keyTyped` - listens for the enter key to be pressed when entering the product information to be sold.

`runClient` - sets up the connection to the server and calls the “runOperations” method. After all operations the client wants to do are complete, then the connection is closed.

`connectToServer` - creates a new socket to connect with the specified server IP.

`getStreams` - after the socket is made, the streams are set up with the server to allow continuous communication between the client and the server.

`runOperations` - Continually reads in from the server to see what the server is passing in.

`closeConnection` - closes the streams and the socket

`mainWindow` - This method sets up the listeners and the rest of the GUI for the main frame that was made in the constructor. The product display is made as a text area in the center of the GUI and is reset by the four buttons action listeners. It is initially set with a product or if there are no products, then it will display a message saying “Nothing in stock.” Four buttons are created and placed with action listeners. The buttons are “next”,” previous”, “buy!”, and “sell.”

`guestWindow` - This GUI set up is similar to the main window, but it is called only when the user continues as a guest on the login window. The difference between the guest window and the main window is the guest window does not have the option to buy or sell, but the user has the option to login.

`sellWindow` - This sets up the GUI for selling a product. There is a single text area that the seller must enter in each part asked and then select the button to place the product on the market.

`sendExistingUserInfo` - sends the username and password to the server that the user entered to login

`sendNewUserInfo` - sends the username and password to the server that the user entered to create an account

`determineMessage` - this method determines what the server wants to communicate/command the ‘Client’ class to do.

###### Server class:

The server class uses multithreading to handle up to four users. The users are all able to interact with the server and the server is able to relay information to and from the database. Below are the methods used.

`Execute` - Create a new user by passing a valid connection to each user that connects.

###### User class:

Establishes connection and gets the streams. This class implements runnable, so the run method is called when the executor executes.

`Run` - Communicates with the client so long as the server does not terminate and close all connections.

###### Database class:

This class connects to the database and has the methods necessary to add information to the database or remove entries.

### User Documentation

###### Initial startup:

When ‘ClientTest’ is run, a window asking for a username and password will appear. If this is the first time accessing the shopping server, then the you can create an account, or you can continue as a guest to view the products. Otherwise, press the login button to login to your account.

###### Create account or login:

If you chose to create an account, then a new window will show up with a display for the product in the middle, and four options around. If you would like to purchase the product on display, then click the button that says “buy!” then the product will be removed from the listing. If you do not wish to buy the product displayed, then you can press “next” to view another item. If you would like to return to the previous item, then select the “previous” button. If at any point you would rather sell an item, then select the “sell” item. A new window will show up to allow you to post your product.

###### Selling:

To place an item on the market, you must first enter in the required product name, product price, product description, your name, and the quantity of that product.

###### Done browsing or selling:

When you are done viewing and using the shopping server, then simply close out of everything.

###### Added features:

One key feature is every buyer can be a seller, and every seller can be a buyer. Once the user logs in or creates an account, they have the choice to purchase a product, or to sell a product.

All products and users are stored on a database. The database has methods to check if usernames and passwords match up as well as creating new users and passwords. The database also keeps track of what account purchased or sold a product. The server acts as a middle man to connect the client to the database.

A quantity feature was added to products for sellers to post multiples of the same product on the market. This is handled by the database as the items are purchased, the number of items in stock will decrease.

The database has a place to keep track of the activity and logs. These are only viewable from the database and if the user desires to know what their account history is like, they can contact the administrator of the database for more information.

An additional GUI for a guest is made to allow a user to view all of the products in the database inventory, but protects all of the products by keeping the buy and sell action out of the GUI since these are features that a user can have access to when they log in or create an account. The user always has the option to log in anytime during their browsing of the products.


### Additional Features added

* Buyer can be a seller with the click of a button. All buyers can be sellers and all sellers can be buyers.
* Database used for user and product management.
* Seller can choose a quantity to allow them to post more than one of the same item.
* Database keeps track of purchase and sale activity for users.
* Users have the option to view items as a guest and login or create account to buy or sell whenever.
* There is no set character limit for the products, so descriptions can be any length and the user can scroll.
* Use of multiple GUIs allows for smooth transitions and organized layout of what the user is allowed to do.

### Source Code
[Link to Source Code](../tree/master/Exam2/28-18_Blackjack_Hard/src)

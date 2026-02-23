
COMPSCI 516 – Eventory: Milestone 3 Submission

👥 Team Members

- Peter De Guzman – Users Guru  
- Chris Moreira – Sellers Guru  
- Diego Rodriguez – Carts Guru  
- Kayla Haeussler – Products Guru  
- Eric Ortega Rodriguez – Social Guru  

---

🎬 Demo Video
  
Watch here: https://youtu.be/oVfOap9iNa4

Each team member demonstrates their implemented functionality in the video and provides a brief walkthrough.

---

🔍 Where to Find Each Guru’s Code

🧾 Users Guru — Peter De Guzman

```
|- db
|    |- create.sql          # Contains SQL statements to create the "Accounts", "Loyalty", and "Address" tables that store information on registered accounts for our website, their total spend and loyalty status, and the address associated with each account.
|    |- load.sql            # Contains SQL statements to load the initial data for the "Accounts", "Loyalty", and "Address" tables.
|    |- data
|       |- Accounts.csv      # This dataset includes initial user accounts with hashed passwords, emails, and account-specific characteristics.
|       |- Loyalty.csv       # This dataset includes total spend, year to date spend, loyalty status, and loyalty points for each account.
|       |- Address.csv       # This dataset includes addresses for each initial user account.
|
|- app
|    |- accounts.py         # Defines Flask methods for logging in to the website, registering new users, and logging out after being authenticated.
|    |- index.py            # Main application routes (e.g., displaying products, linking to cart).
|    |- models
|    |- account.py          # Defines an Account class that contains methods for loading users, confirming email addresses, existence, and returning user accounts if authenticated.
|    |- templates
|         |- index.html     # Frontend template for landing page, logging into the website. Displays all purchase history for the authenticated user.
```

---

🛒 Cart Guru — Diego Rodriguez

```
|- db
|    |- create.sql          # Contains SQL statements to create the Cart table (and other related tables).
|    |- load.sql            # Contains SQL statements to enable the cart database.
|    |- data
|       |- Cart.csv         # Creating some starting open carts for some accounts.
|
|- app
|    |- cart.py             # Defines Flask routes for cart functionalities (view, add, increment, decrement).
|    |- index.py            # Main application routes (e.g., displaying products, linking to cart).
|    |- models
|    |    |- cart.py        # Contains the CartItem model class with methods for database operations (fetch, insert, update, delete).
|    |- templates
|         |- cart.html      # Frontend template for displaying the cart, including product name, quantity, unit price, and total price.
|         |- index.html     # Main page template showing available products and "Add to Cart" and "Go to Cart" buttons.
```

---

🛍️ Product Guru — Kayla Haeussler

```
|- db
|    |- create.sql         # Contains SQL statements to create the Products_2 table.
|    |- load.sql           # Contains SQL statements to create the Products_2 database.
|    |- data
|       |- Products_2.csv  # Product data (name, description, sellerid, price, categoryid, availability status, image name).
|
|- app
|    |- index.py           # Main application routes (e.g., displaying products, filtering).
|    |- models
|    |    |- product_2.py  # Contains the Product_2 class with methods for getting specific products based on id, getting all available products, and getting the top k most expensive products based on user inputted k.
|    |- templates
|         |- index.html    # Main page template showing available products and filtering functionality.
|    |- static
|         |- images        # Folder of product images, file names are the same as the image column in Products_2.csv.
```

---

📦 Sellers Guru — Chris Moreira

```
|- db
|    |- create.sql          # Contains SQL statements to create the "Inventory", "LineItem" tables that store information about available inventory QTY for each product, LineItem composition of each order.
|    |- load.sql            # Contains SQL statement to load the initial data for the above tables.
|    |- data
|       |- Inventory.csv    # This dataset includes a sample of Products, sellers of those products, QTY available and when inventory was updated.
|       |- LineItem.csv     # This dataset includes orders broken up by each line, fulfillment status of each line, QTY, and TimeStamps that track fulfillment.
|
|- app
|    |- inventory.py        # Defines Flask methods for who can enter inventory management page (sellers), and functionality to add/remove QTY and delist products.
|    |- index.py            # Main application route calling inventory management function.
|    |- models
|    |- inventory.py        # Defines a class that contains methods for managing inventory, seeing only products for that specific seller, editing available QTY for those products.
|    |- templates
|         |- index.html     # Frontend template for landing page, logging into the website and accessing inventory management page.
|         |- inventory.html # Frontend template for Inventory Management Page.
```

---

💬 Social Guru — Eric Ortega Rodriguez

```
|- db
|    |- create.sql          # Defines Product_Reviews and Seller_Reviews tables to store user feedback.
|    |- load.sql            # Populates demo review data for testing (e.g., comments, ratings).
|
|- app
|    |- reviews.py          # Flask route '/reviews' fetches the 5 most recent reviews by the logged-in user.
|    |- models
|    |    |- review.py      # Review class with `get_recent_by_accountid()` to fetch and merge both product and seller reviews.
|
|- templates
|    |- reviews.html        # Displays user’s reviews in a table (type, rating, comment, time).
|    |- index.html          # Links to the reviews section (may display a button or link to access reviews).
|    |- base.html           # Shared layout for consistent design.
```

---
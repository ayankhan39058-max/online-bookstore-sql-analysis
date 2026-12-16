# Online bookstore SQL analysis

SQL queries on a small online bookstore database. They cover sales, customers and stock, and answer 19 business questions.

## Database

The database is called `OnlineBookstore` and has three tables.

- Books: Book_ID, Title, Author, Genre, Published_Year, Price, Stock
- Customers: Customer_ID, Name, Email, Phone, City, Country
- Orders: Order_ID, Customer_ID, Book_ID, Order_Date, Quantity, Total_Amount

Orders links to Customers and Books through foreign keys.

## Basic queries

- Books in the Fiction genre
- Books published after 1950
- Customers from Canada
- Orders placed in November 2023
- The most expensive book
- Orders with a quantity above 1
- Orders with a total above $20
- All genres in the Books table
- The book with the lowest stock
- Total revenue from all orders

## Advanced queries

- Total books sold per genre
- Average price of Fantasy books
- Customers with at least 2 orders
- The most frequently ordered book
- The 3 most expensive Fantasy books
- Total quantity sold per author
- Cities of customers who spent over $30
- The customer who spent the most
- Stock remaining after all orders

## SQL used

CREATE TABLE, primary and foreign keys, WHERE, ORDER BY, LIMIT, DISTINCT, GROUP BY, HAVING, JOIN, LEFT JOIN, SUM, AVG, COUNT, COALESCE.

## How to run

1. Create the database and tables with the first part of `SQL PROJECT.sql`.
2. Load your data into the three tables.
3. Run the queries one by one.

## Author

Ayan Imran Khan, [GitHub](https://github.com/ayankhan39058-max)

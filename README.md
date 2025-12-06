Sales Revenue Analytics Web API
This project is a .NET Core Web API that processes sales data from a CSV file, stores it in a SQL Server database, and exposes endpoints for analytics such as revenue calculation.


Features:
Upload CSV and automatically insert records into the database
Prevents duplicate product, order, and customer entries
Normalized database structure: 
• Customers
• Products
• Orders
• OrderItems

Calculates total revenue based on date filters
Uses EF Core and CsvHelper library



Technologies Used:
.NET 6  Web API
Entity Framework Core
MSSQL Server

CsvHelper
Layered architecture (Controller -> Service -> Data)


API Endpoints:https://localhost:7147/swagger/index.html
 
1. Upload CSV
Method: POST
URL: https://localhost:7147/CsvImport/upload
Body: "form-data" → Key: file → Upload .csv file

2. Get Total Revenue
Method: GET
URL: https://localhost:7147/Revenue/total?startDate=YYYY-MM-dd&enddate=YYYY-MM-dd



Required CSV File Format:

The CSV file must contain the following headers exactly:
Order ID
Product ID
Customer ID
Product Name
Category
Region
Date of Sale
Quantity Sold
Unit Price
Discount
Shipping Cost
Payment Method
Customer Name
Customer Email
Customer Address

Example CSV row:
1001,P123,C456,UltraBoost Running Shoes,Shoes,North America,2023-12-15,2,180.00,0.10,10.00,Credit Card,John Smith,john@email.com,"123 Main St"



How to Test Using Postman:
1. Open Postman
2. Select POST request
3. Enter URL: http://localhost:5001/api/csvimport/upload
4. Go to "Body" → Select "form-data"
5. Add File Key: file → Select your CSV
6. Send request
7. Response should be: CSV imported successfully

To check revenue: Send GET request with date range.



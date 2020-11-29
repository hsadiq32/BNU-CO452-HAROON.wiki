# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design
![Classes](https://raw.githubusercontent.com/hsadiq32/BNU-CO452-HAROON/master/app05-stock/Classes.JPG)
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)

![UML: Class Diagram](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/UML.JPG)   
*The student must replace this UML diagram with their own class diagram!*
## Testing

### Black Box Testing (10 marks)
*The student complete the following black box tests*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added | Added Successfully | |
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added | Added Successfully | |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added | Added Successfully | |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added |Added Successfully  | |
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added | Added Successfully | |
| 06 | Add Product<br/>(duplicate ID) | id = 113,<br/> name = "Google Pixel 5" | Error Message | ID Conflict Error Message | |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Empty Name Error Message | |
| 08 | Remove Product | id = 113| Product removed | Removed Successfully | |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message | ID Not Found Error Message | |
| 10 | Print All Products | Print Chosen | 4 products listed | 4 products printed | |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 | Delivered 8 Stock Successfully | |
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message | Invalid Inputted Quantity Error Message | |
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 | Sold 2 Stock Successfully, quantity = 6 | |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | Error Message | Not enough stock available for inputted quantity Error Message | |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message | Invalid Inputted Quantity Error Message | |   
| 16 | Search Product Name | name = "Samsung" | 2 Products Listed | 2 Products Listed - found 2 Names | |
| 17 | Search Product ID | name = "112" | 1 Products Listed | 1 Products Listed - found ID | |
| 18 | Low Stock | amount = 2 | 3 Products Listed | 3 Products Listed | |
| 19 | Low Stock Bigger Amount | amount = 10 | 4 Products Listed | 4 Products Listed | |
| 20 | Restock | amount = 3 | Restock 3 Products | Restock 3 Products | |
| 21 | Restock low amount | amount = 2 | Restock 0 Products | Restock 0 Products | |
| 22 | Rename | ID=112 Name=Pixel 4a | Replaced 'Samsung Galaxy S20' with 'Pixel 4a' | Replaced 'Samsung Galaxy S20' with 'Pixel 4a' | |
| 23 | Rename | ID=204 Name=iPhone 3Gs | Error Message | Invalid ID Error Message | |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[add 1-7.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/add%201-7.txt)   
[remove 8-9.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/remove%208-9.txt)   
[print 10.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/print%2010.txt)   
[deliver 11-12.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/deliver%2011-12.txt)   
[sell 13-15.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/sell%2013-15.txt)   
[search 16-17.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/search%2016-17.txt)   
[lowstock 18-19.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/lowstock%2018-19.txt)   
[restock 20-21.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/restock%2020-21.txt)   
[rename 22-23.txt](https://github.com/hsadiq32/BNU-CO452-HAROON/blob/master/app05-stock/rename%2022-23.txt)   
## Evaluation (10  Marks)
**1.** Add Login System allowing Employees to manage stock while customers would have accounts with less root features but possess a basket option solely for buying and tracking orders.

**2.** Using SQL database for storing program data instead of temporarily being stored in the RAM which resets every time the program restarts.

**3.** Creating a API Java central server to ping product data live from the stock warehouse allowing the system to be integrated anywhere with an internet connection, allowing customers to browse and access products on the go and employees to manage stock data in different locations. Which also gives the possibilities of stitching a front end GUI with information fed by this API server, allowing a wider degree of potential customers.

**4.** Add encryption to keep variable data safe, especially if customers will be ordering with this system.

**5.** Have a History log for all activity to be filtered for many solutions, for example purchase history for a customer, statistics on sale data, invoice reports and much more.


*The student must write a simple evaluation which includes 5 suggested improvements*

Inventory and Sales Web System (PHP + MySQL)

1. Copy this folder to C:\xampp\htdocs\inventory and start Apache and MySQL in XAMPP.
2. In phpMyAdmin, import database.sql (it creates inventory_sales_db with sample items).
3. Open http://localhost/inventory/setup.php once to create the login accounts, then delete setup.php.
4. Open http://localhost/inventory/login.php
   admin / admin123    -> Inventory dashboard
   cashier / cashier123 -> Cashier dashboard
If your MySQL has a root password, change it in config.php.

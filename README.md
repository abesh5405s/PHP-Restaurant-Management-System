PHP Restaurant Management System

This is a full-stack restaurant website project built with PHP and MySQL. It features a dynamic customer-facing website for browsing menus, ordering food, and reserving tables. It also includes a comprehensive admin panel to manage all website content, orders, and reservations.

Features

Customer-Facing Website

Dynamic Menus: Menus and categories are loaded directly from the database.

Table Reservation: A form for customers to request a table reservation.

Online Food Ordering: A complete system for customers to select menu items and place an order for delivery.

Image Gallery: A gallery section to showcase restaurant photos.

Contact Form: An AJAX-powered contact form for customer inquiries.

Responsive Design: Built with Bootstrap to work on mobile devices and desktops.

Admin Panel (/admin)

Dashboard: View key statistics like total orders, pending reservations, and total clients.

Website Settings: Easily update the restaurant's name, address, phone number, and email from a settings page.

Menu Management: Add, edit, and delete menu categories and individual menu items (including images, descriptions, and prices).

Order Management: View all incoming food orders, mark them as delivered, or cancel them.

Reservation Management: View, approve, or cancel table reservations.

Gallery Management: Upload and delete images for the website's gallery.

Client Management: View a list of all customers who have placed an order or reservation.

User Management: Add or remove admin users who can access the panel.

Technology Stack

Backend: PHP

Database: MySQL

Frontend: HTML, CSS, Bootstrap, JavaScript, jQuery, AJAX

Installation and Setup

Follow these steps to get the project running on your local server.

1. Prerequisites

A local server environment (e.g., XAMPP, WAMP, or MAMP).

A database management tool like phpMyAdmin (usually included with XAMPP).

2. Database Setup

Start your Apache and MySQL services in your local server control panel.

Open phpMyAdmin (e.g., http://localhost/phpmyadmin/).

Create a new, empty database. The original name is restaurant_website, but you can name it anything.

Select your new database and go to the Import tab.

Upload the restaurant_website.sql file provided in this repository and run the import. This will create all the necessary tables and add some default data.

3. Configure the Connection

You must update the PHP files to connect to your new database.

Open the following two files in your code editor:

/connect.php

/admin/connect.php

In both files, edit these lines to match your database credentials:

$dsn = 'mysql:host=localhost;dbname=your_database_name'; // Change 'restaurant_website' if you used a different name
$user = 'your_username'; // Your MySQL username (e.g., 'root')
$pass = 'your_password';     // Your MySQL password (often empty '' by default on XAMPP)


4. Run the Project

Place the entire project folder inside your server's web root directory (e.g., C:/xampp/htdocs/).

Open your web browser and navigate to your project's folder:

Website: http://localhost/your-project-folder-name/

Admin Panel: http://localhost/your-project-folder-name/admin/

Using the Admin Panel

This is where you will manage your website's content.

Login

URL: http://localhost/your-project-folder-name/admin/

Default Username: admin_user

Default Password: 123456789

IMPORTANT: Change Admin Password

Once logged in, go to the Users section.

Add a new admin user with your own secure password and then delete the default admin_user for security.

Update Your Restaurant Info

Go to the Website Settings page.

Update the restaurant name, address, email, and phone number.

This information will automatically appear in the website's footer and contact page.

Credits

This project is based on the original repository restaurant-website-php-mysql by jairiidriss.

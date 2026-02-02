# 📚 Folklorebook - E-Book Store

An online bookstore management system built with PHP and MySQL, providing a platform for selling books with user-friendly features for both customers and administrators.

![Project Screenshot](screenshot.png)

## ✨ Features

### User Features
- 🔐 User Registration & Authentication
- 🛒 Shopping Cart Management
- 📖 Browse & Search Products
- 👁️ View Product Details
- 📱 Responsive Design

### Admin Features
- 📊 Dashboard with Statistics
- ➕ Add/Update/Delete Products
- 👥 User Management
- 📦 Order Management
- 📈 Sales Overview

## 🛠️ Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** PHP
- **Database:** MySQL
- **Icons:** Font Awesome 6.0.0
- **Server:** XAMPP (Apache + MySQL)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- [XAMPP](https://www.apachefriends.org/download.html) (or any PHP server with MySQL)
- Web Browser (Chrome, Firefox, etc.)
- Git

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/benhmidamolka/folklorebook-ebook-store.git
cd folklorebook-ebook-store
```

### 2. Setup Database

1. Start XAMPP and run Apache & MySQL
2. Open phpMyAdmin (http://localhost/phpmyadmin)
3. Create a new database named `shop_db`
4. Import the database schema:
   - Click on `shop_db`
   - Go to "Import" tab
   - Select `database/shop_db.sql` file
   - Click "Go"

### 3. Configure Database Connection

1. Copy `config.example.php` to `config.php`
2. Update the database credentials if needed:

```php
<?php
$conn = mysqli_connect('localhost','root','','shop_db',3306) or die('connection failed');
?>
```

### 4. Setup Project Directory

1. Copy all project files to your XAMPP htdocs folder:
   ```bash
   # On Windows
   C:\xampp\htdocs\folklorebook\
   
   # On Mac/Linux
   /Applications/XAMPP/htdocs/folklorebook/
   ```

2. Create the `uploaded_img` directory for product images:
   ```bash
   mkdir uploaded_img
   ```

### 5. Access the Application

Open your browser and navigate to:
```
http://localhost/folklorebook/
```

## 📁 Project Structure

```
folklorebook-ebook-store/
├── css/
│   ├── style.css
│   └── admin_style.css
├── js/
│   ├── script.js
│   └── admin_script.js
├── images/
│   └── (static images)
├── uploaded_img/
│   └── (product images)
├── database/
│   └── shop_db.sql
├── about.php
├── admin_header.php
├── admin_orders.php
├── admin_page.php
├── admin_products.php
├── admin_update_product.php
├── admin_users.php
├── cart.php
├── config.php
├── footer.php
├── header.php
├── home.php
├── login.php
├── logout.php
├── register.php
├── shop.php
├── view_page.php
└── README.md
```

## 👤 Default Admin Credentials

After importing the database, you can create an admin account by:
1. Register a new account
2. Manually update the `user_type` to 'admin' in the database

Or insert directly in phpMyAdmin:
```sql
INSERT INTO `users` (`name`, `email`, `password`, `user_type`) 
VALUES ('Admin', 'admin@example.com', MD5('admin123'), 'admin');
```

**Login credentials:**
- Email: admin@example.com
- Password: admin123

⚠️ **Change these credentials immediately after first login!**

## 🔒 Security Notes

- Passwords are hashed using MD5 (consider upgrading to bcrypt/password_hash)
- Keep `config.php` out of version control
- Never commit real database credentials
- Validate and sanitize all user inputs
- Use prepared statements to prevent SQL injection

## 🐛 Known Issues

- MD5 hashing should be upgraded to more secure methods
- Some SQL queries are vulnerable to injection (need to use prepared statements)
- File upload validation needs enhancement

## 🔄 Future Enhancements

- [ ] Payment gateway integration
- [ ] Email notifications
- [ ] Advanced search and filtering
- [ ] User reviews and ratings
- [ ] Order tracking system
- [ ] Wishlist functionality
- [ ] PDF invoice generation

## 👥 Authors

- **Molka** - Developer
- **Sahar** - Developer

## 📞 Contact

- Email: molka.29@gmail.com
- Phone: +216 98452169, +216 50415333

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Font Awesome for icons
- XAMPP for local development environment
- All contributors and testers

---

⭐ If you find this project useful, please consider giving it a star!

**Note:** This is a student/learning project. For production use, implement proper security measures and best practices.

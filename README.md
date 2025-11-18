# ☕ Coffee Shop Management System

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![NetBeans](https://img.shields.io/badge/apache%20netbeans-1B6AC6?style=for-the-badge&logo=apache%20netbeans%20IDE&logoColor=white)

**A comprehensive desktop application for managing coffee shop operations, built with Java Swing and MySQL**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Database Setup](#-database-setup) • [Contact](#-connect-with-me)

</div>

---

## 📋 About The Project

Coffee Shop Management System is a feature-rich desktop application designed to streamline coffee shop operations. This application provides an intuitive GUI for managing inventory, processing sales, and tracking business performance. Built with Java Swing for a responsive user interface and MySQL for robust data management.

### ✨ Features

- 🔐 **Secure Authentication System**
  - User login with role-based access control
  - Seller authentication and session management

- 📦 **Items Management**
  - Add, edit, and delete menu items
  - Categorize products (Coffee, Tea, Snacks, etc.)
  - Real-time price management
  - Dynamic filtering and search functionality

- 💰 **Sales Processing**
  - Quick and efficient point-of-sale interface
  - Real-time calculation of totals
  - Transaction recording and tracking

- 📊 **Sales Reports**
  - View comprehensive sales history
  - Track business performance
  - Generate sales analytics

- 🎨 **Modern User Interface**
  - Clean and intuitive design
  - Color-coded sections for easy navigation
  - Responsive layout optimized for desktop use

---

## 🛠️ Technologies Used

- **Language:** Java (JDK 8 or higher)
- **GUI Framework:** Java Swing
- **Database:** MySQL
- **JDBC Driver:** MySQL Connector/J
- **IDE:** Apache NetBeans
- **Build Tool:** Apache Ant
- **Additional Libraries:**
  - `rs2xml.jar` - For database table rendering

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK)** 8 or higher
  ```bash
  java -version
  ```

- **MySQL Server** 5.7 or higher
  ```bash
  mysql --version
  ```

- **Apache NetBeans IDE** (recommended) or any Java IDE
- **MySQL Connector/J** JDBC Driver

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ketsar28/ordering-application-gui.git
cd ordering-application-gui
```

### 2. Database Setup

1. Start your MySQL server
2. Create a new database:

```sql
CREATE DATABASE coffeeshop_db;
USE coffeeshop_db;
```

3. Create the required tables:

```sql
-- Users Table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'seller',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Items Table
CREATE TABLE items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sales Table
CREATE TABLE sales (
    id INT AUTO_INCREMENT PRIMARY KEY,
    item_id INT,
    item_name VARCHAR(100),
    quantity INT,
    price DECIMAL(10, 2),
    total DECIMAL(10, 2),
    seller_id INT,
    sale_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (item_id) REFERENCES items(id),
    FOREIGN KEY (seller_id) REFERENCES users(id)
);
```

4. Insert a default user (optional):

```sql
INSERT INTO users (username, password, role)
VALUES ('admin', 'admin123', 'admin');
```

### 3. Configure Database Connection

Update the database connection settings in the source files:

1. Locate the database connection parameters in the Java files
2. Update the following:
   - `DB_URL`: `jdbc:mysql://localhost:3306/coffeeshop_db`
   - `DB_USER`: Your MySQL username (default: `root`)
   - `DB_PASSWORD`: Your MySQL password

### 4. Add Required Libraries

1. Download [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/)
2. Download `rs2xml.jar` for table utilities
3. Add the JAR files to your project's library path:
   - In NetBeans: Right-click project → Properties → Libraries → Add JAR/Folder

### 5. Build and Run

#### Using NetBeans:
1. Open the project in NetBeans
2. Right-click the project and select "Clean and Build"
3. Click "Run" or press F6

#### Using Command Line:
```bash
# Build the project
ant clean
ant compile
ant jar

# Run the application
java -jar dist/OrderingApplication.jar
```

---

## 💻 Usage

### Login
1. Launch the application
2. Enter your username and password
3. Click "Sign In" to access the system

### Managing Items
1. Navigate to "Items Management"
2. **Add Item:** Fill in name, category, and price, then click "Add"
3. **Edit Item:** Select an item from the table, modify details, then click "Edit"
4. **Delete Item:** Select an item and click "Delete"
5. **Filter Items:** Use the dropdown to filter by category

### Processing Sales
1. Navigate to "Selling"
2. Select items to sell
3. Enter quantity
4. Review the total amount
5. Complete the transaction

### Viewing Sales Reports
1. Navigate to "View Sells"
2. Browse through sales history
3. Analyze sales data and performance metrics

---

## 📸 Screenshots

<!-- Add screenshots here -->
```
[Login Screen]          [Items Management]       [Sales Interface]
```

*Note: Screenshots will be added soon*

---

## 🏗️ Project Structure

```
ordering-application-gui/
├── src/
│   └── management/
│       ├── management.java          # Main entry point
│       └── gui/
│           ├── Login.java           # Login interface
│           ├── Items.java           # Items management GUI
│           ├── Selling.java         # Sales processing GUI
│           └── ViewSells.java       # Sales report viewer
├── nbproject/                       # NetBeans project files
├── build.xml                        # Ant build configuration
├── CoffeeManagement.iml            # IntelliJ module file
└── README.md                        # Project documentation
```

---

## 🔧 Configuration

### Database Configuration
Update the following constants in your Java files:

```java
private static final String DB_URL = "jdbc:mysql://localhost:3306/coffeeshop_db";
private static final String DB_USER = "your_username";
private static final String DB_PASSWORD = "your_password";
private static final String DB_DRIVER = "com.mysql.cj.jdbc.Driver";
```

---

## 🐛 Troubleshooting

### Common Issues

**Problem:** `ClassNotFoundException: com.mysql.cj.jdbc.Driver`
- **Solution:** Ensure MySQL Connector/J is added to your project libraries

**Problem:** `SQLException: Access denied for user`
- **Solution:** Verify your MySQL username and password in the configuration

**Problem:** Tables not found
- **Solution:** Run the database setup SQL scripts to create required tables

**Problem:** Application won't start
- **Solution:** Check that JDK 8 or higher is installed and properly configured

---

## 🚀 Future Enhancements

- [ ] Add user registration functionality
- [ ] Implement advanced reporting and analytics
- [ ] Add inventory tracking and low-stock alerts
- [ ] Export sales reports to PDF/Excel
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Barcode scanner integration
- [ ] Receipt printing functionality

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions for improvements:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📞 Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello!)

</div>

---

## 📄 License & Copyright

```
Copyright © 2025 Ketsar Ali

This project is created and maintained by Ketsar Ali.
All rights reserved.

Permission is hereby granted to use this software for educational
and personal purposes. For commercial use, please contact the author.
```

---

<div align="center">

**⭐ If you find this project useful, please consider giving it a star! ⭐**

Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28/)

</div>

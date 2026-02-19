# MySQL connection guide – Shopping Cart (Spring Boot)

Your app is already configured to use MySQL in `src/main/resources/application.properties`. You only need to install MySQL, create the database/user, and (if needed) adjust the credentials.

---

## 1. Install MySQL on Windows

1. **Download MySQL**
   - Go to: https://dev.mysql.com/downloads/installer/
   - Download **MySQL Installer for Windows** (e.g. `mysql-installer-community-*.msi`).

2. **Run the installer**
   - Choose **Developer Default** or **Server only**.
   - Complete the steps until you reach **Accounts and Roles**.
   - Set a **root password** (e.g. `root` if you want to match the current config).
   - Remember this password for step 3.

3. **Finish installation**
   - Keep default port **3306**.
   - Start MySQL Server when the installer asks.
   - You can also start/stop it from **Services** (search “Services” in Windows) — look for **MySQL80** (or your version).

---

## 2. Create the database and user (optional)

Your app uses:

- **Database:** `ecommerce_db`
- **User:** `root`
- **Password:** `root` (in `application.properties`)

### Option A: Use root with password `root`

1. Open **Command Prompt** or **PowerShell**.
2. Go to MySQL `bin` (example path):
   ```text
   cd "C:\Program Files\MySQL\MySQL Server 8.0\bin"
   ```
3. Log in (use the password you set during install):
   ```text
   mysql -u root -p
   ```
4. Create the database and exit:
   ```sql
   CREATE DATABASE IF NOT EXISTS ecommerce_db;
   EXIT;
   ```
5. If your MySQL root password is **not** `root`, either:
   - Change it to `root`:
     ```sql
     ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
     ```
   - Or update `application.properties` (see step 3 below).

### Option B: Create a separate user

Run in MySQL (after `mysql -u root -p`):

```sql
CREATE DATABASE IF NOT EXISTS ecommerce_db;

CREATE USER 'ecom_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON ecommerce_db.* TO 'ecom_user'@'localhost';
FLUSH PRIVILEGES;

EXIT;
```

Then in `application.properties` use:
- `spring.datasource.username=ecom_user`
- `spring.datasource.password=your_password`

---

## 3. Match credentials in `application.properties`

Your app reads these from `src/main/resources/application.properties`:

| Setting   | Current value                          | What to do |
|----------|----------------------------------------|------------|
| URL      | `jdbc:mysql://localhost:3306/ecommerce_db` | Change only if your MySQL is on another host/port or DB name. |
| Username | `root`                                 | Use the MySQL user you want to connect as. |
| Password | `root`                                 | Use that user’s MySQL password. |

If you use a different user/password or database name, edit:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=root
spring.datasource.password=root
```

---

## 4. Run the application

1. Ensure **MySQL Server is running** (check in Windows Services or from the installer).
2. From the project folder:
   ```text
   cd shopping-cart-spring-boot
   .\mvnw.cmd spring-boot:run
   ```
3. If you see “Started ShoppingCartApplication” and no datasource errors, the app is connected to MySQL.
4. Tables will be created automatically in `ecommerce_db` because of `spring.jpa.hibernate.ddl-auto=update`.

---

## 5. Troubleshooting

| Problem | What to do |
|--------|------------|
| **Access denied for user 'root'@'localhost'** | Password in `application.properties` does not match MySQL. Fix the password in MySQL or in `application.properties`. |
| **Unknown database 'ecommerce_db'** | Run `CREATE DATABASE ecommerce_db;` in MySQL (see step 2). |
| **Communications link failure** | MySQL is not running or not on port 3306. Start MySQL and check port. |
| **Port 3306 in use** | If MySQL is on another port (e.g. 3307), set: `spring.datasource.url=jdbc:mysql://localhost:3307/ecommerce_db` |

---

## Quick checklist

- [ ] MySQL Server installed and running.
- [ ] Database `ecommerce_db` created.
- [ ] User and password in `application.properties` match MySQL.
- [ ] Run app with `.\mvnw.cmd spring-boot:run`.

# Restaurant Java App

A desktop restaurant management app built with **JavaFX** and **MySQL**: browse the menu, build an order, take payment and process orders in the background, plus table reservations.

## Tech stack

- Java + JavaFX 20 (UI)
- MySQL with JDBC (`mysql-connector-j`)
- Maven

## Project structure

```
src/main/java/Danpegado/
  app/        MainApp (JavaFX UI)
  dao/        database access (customers, menu items, orders, reservations)
  model/      Customer, MenuItem, Order, OrderItem
  service/    OrderService, OrderProcessor (async), ReservationService
  util/       DBConnection
```

## Setup

1. Create the database with `restaurant_schema.sql` in MySQL.
2. Set the connection details as environment variables:

   ```
   DB_URL=jdbc:mysql://localhost:3306/restaurantdb?serverTimezone=UTC
   DB_USER=root
   DB_PASS=your_password
   ```

3. Run the app:

   ```
   mvn javafx:run
   ```

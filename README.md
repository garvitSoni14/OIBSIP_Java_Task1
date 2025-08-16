# 🚉 Railway Reservation System (Java + JDBC)

This project is **Task-1** of the **OIB-SIP Java Internship**.  
It is a **console-based Railway Reservation System** implemented in **Java** using **JDBC** and **MySQL**.  

The system allows users to:  
- Add new reservation records.  
- Delete a reservation by PNR number.  
- View all reservation records.  
- Exit the program.  

---

## 📌 Features  

✅ User login with MySQL credentials.  
✅ Random **PNR number** generation for each booking.  
✅ Insert reservation details (Passenger Name, Train Number, Class Type, Journey Date, From, To).  
✅ Delete a record using **PNR number**.  
✅ Display all stored reservations in a structured format.  
✅ Proper exception handling with JDBC.  

---

## 🛠️ Tech Stack  

- **Language**: Java  
- **Database**: MySQL  
- **Connectivity**: JDBC  

---

## 📂 Database Setup  

Before running the project, create the required database and table in MySQL.  

```sql
CREATE DATABASE reservation_system_db;

USE reservation_system_db;

CREATE TABLE reservations (
    pnr_number INT PRIMARY KEY,
    passenger_name VARCHAR(100),
    train_number VARCHAR(20),
    class_type VARCHAR(20),
    journey_date DATE,
    from_location VARCHAR(100),
    to_location VARCHAR(100)
);
```

---

## 🚀 How to Run  

1. **Clone the repository**  
   ```bash
   git clone https://github.com/your-username/ReservationSystem.git
   cd ReservationSystem
   ```

2. **Configure MySQL**  
   - Make sure MySQL is installed and running.  
   - Update your MySQL **username & password** when prompted in the program.  

3. **Compile the Java program**  
   ```bash
   javac ReservationSystem.java
   ```

4. **Run the program**  
   ```bash
   java ReservationSystem
   ```

---

## 📸 Sample Output  

```
Enter Username : root
Enter Password : ****
User Connection Granted.

Enter the choice :
1. Insert Record.
2. Delete Record.
3. Show All Records.
4. Exit.

Choice: 1
Enter the passenger name : John Doe
Enter the train number : 12345
Enter the class type : Sleeper
Enter the Journey date as 'YYYY-MM-DD' format
2025-08-20
Enter the starting place : Delhi
Enter the destination place : Mumbai
Record added successfully.
```

---

## 📌 Future Enhancements  

🔹 Add **Update Record** functionality.  
🔹 Add **Search by Passenger Name or Train Number**.  
🔹 Add a **GUI version** (Swing/JavaFX).  
🔹 Implement **admin & user roles**.  

---

## 🤝 Contributing  

Contributions are welcome! Feel free to fork this repo and create a pull request with improvements.  

---

## 📜 License  

This project is licensed under the **MIT License** – you are free to use, modify, and distribute it.  

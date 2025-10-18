# Electricity Bill Manager

A **Java Swing-based GUI application** to calculate, store, and manage electricity bills. The application connects to a **MySQL database** to save customer records, calculates bills based on units consumed, and allows users to search and view records through an intuitive, user-friendly interface.

---

## Features

- **Bill Calculation** based on units consumed:
  - First 100 units: ₹5/unit
  - Next 100 units: ₹7/unit
  - Above 200 units: ₹10/unit
- **Save Bills**: Stores customer name, units, and amount in a MySQL database.
- **Search Functionality**: Retrieve bill details by customer name.
- **User-Friendly GUI**: Modern design with clear layout, fonts, and colored buttons.

<img width="514" height="496" alt="e2" src="https://github.com/user-attachments/assets/c9cd1811-bace-4bb7-b773-4e4f1c23d643" />
<img width="506" height="485" alt="e3" src="https://github.com/user-attachments/assets/4d5c2675-17cb-4939-9e39-05f61c5a427c" />
<img width="505" height="493" alt="e1" src="https://github.com/user-attachments/assets/ea464561-ff69-4307-8dd3-faf7026b47eb" />


## Technologies Used

- **Java** (Swing for GUI)
- **MySQL** (Database)
- **JDBC** (Database connectivity)


<img width="1470" height="956" alt="mySQL" src="https://github.com/user-attachments/assets/41288e88-8a32-4d18-abc9-aa4d586131e4" />


## MySQL Setup

1. **Create the database**
```sql
CREATE DATABASE IF NOT EXISTS electricity;
USE electricity;

CREATE TABLE IF NOT EXISTS electricity_bill (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    units INT NOT NULL,
    amount INT NOT NULL
);
SELECT * FROM electricity_bill;

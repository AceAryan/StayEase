# StayEase – Database Schema Reference

## Entities (12 tables)

| # | Table | Purpose |
|---|-------|---------|
| 1 | `Roles` | System-level roles (Student, Warden, Technician) |
| 2 | `Members` | All hostel-associated individuals |
| 3 | `Hostels` | Hostel buildings |
| 4 | `Rooms` | Room-level details per hostel |
| 5 | `Room_Allocations` | Active and historical room assignments |
| 6 | `Furniture_Inventory` | Furniture items tracked per room |
| 7 | `Visitor_Logs` | External visitor entries |
| 8 | `Member_Movement_Logs` | Student exit/entry tracking |
| 9 | `Fee_Structures` | Fee type definitions per academic year |
| 10 | `Payments` | Payment records per member |
| 11 | `Complaint_Types` | Master classification for complaints |
| 12 | `Complaints` | Complaint records with resolution tracking |

---

## Schema

### Roles
```sql
CREATE TABLE Roles (
    Role_ID   INT PRIMARY KEY,
    Role_Name VARCHAR(100) NOT NULL UNIQUE,
    Description TEXT NOT NULL
);
```

### Members
```sql
CREATE TABLE Members (
    Member_ID         INT PRIMARY KEY,
    First_Name        VARCHAR(100) NOT NULL,
    Last_Name         VARCHAR(100),
    Gender            CHAR(1) NOT NULL CHECK (Gender IN ('M', 'F')),
    Age               INT NOT NULL CHECK (Age > 0),
    Contact_Number    VARCHAR(15) NOT NULL UNIQUE,
    Email             VARCHAR(150) NOT NULL UNIQUE,
    Emergency_Contact VARCHAR(15),
    Image_Path        VARCHAR(255) NOT NULL DEFAULT 'uploads/default.png',
    Role_ID           INT NOT NULL,
    Status            VARCHAR(20) NOT NULL CHECK (Status IN ('Active', 'Inactive')),
    CONSTRAINT fk_member_role FOREIGN KEY (Role_ID)
        REFERENCES Roles(Role_ID) ON UPDATE CASCADE ON DELETE RESTRICT
);
```

### Hostels
```sql
CREATE TABLE Hostels (
    Hostel_ID   INT PRIMARY KEY,
    Hostel_Name VARCHAR(150) NOT NULL UNIQUE,
    Hostel_Type VARCHAR(5) NOT NULL CHECK (Hostel_Type IN ('Boys', 'Girls')),
    Total_Floors INT NOT NULL CHECK (Total_Floors > 0),
    Warden_ID   INT NOT NULL,
    CONSTRAINT fk_hostel_warden FOREIGN KEY (Warden_ID)
        REFERENCES Members(Member_ID) ON UPDATE CASCADE ON DELETE RESTRICT
);
```

### Rooms
```sql
CREATE TABLE Rooms (
    Room_ID     INT PRIMARY KEY,
    Room_Number VARCHAR(20) NOT NULL,
    Hostel_ID   INT NOT NULL,
    Floor_Number INT NOT NULL,
    Capacity    INT NOT NULL CHECK (Capacity > 0),
    CONSTRAINT unique_room_per_hostel UNIQUE (Hostel_ID, Room_Number),
    CONSTRAINT fk_room_hostel FOREIGN KEY (Hostel_ID)
        REFERENCES Hostels(Hostel_ID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

### Room_Allocations
```sql
CREATE TABLE Room_Allocations (
    Allocation_ID   INT PRIMARY KEY,
    Member_ID       INT NOT NULL,
    Room_ID         INT NOT NULL,
    Allocation_Date DATE NOT NULL,
    Check_Out_Date  DATE,
    Status          VARCHAR(20) NOT NULL CHECK (Status IN ('Active', 'Inactive')),
    CONSTRAINT chk_checkout_date
        CHECK (Check_Out_Date > Allocation_Date OR Check_Out_Date IS NULL),
    CONSTRAINT fk_allocation_member FOREIGN KEY (Member_ID)
        REFERENCES Members(Member_ID) ON UPDATE CASCADE ON DELETE CASCADE,
    CONSTRAINT fk_allocation_room FOREIGN KEY (Room_ID)
        REFERENCES Rooms(Room_ID) ON UPDATE CASCADE ON DELETE CASCADE
);
```
> One member can have only one `Active` allocation at a time — enforced at application layer.

### Furniture_Inventory
```sql
CREATE TABLE Furniture_Inventory (
    Furniture_ID      INT PRIMARY KEY,
    Item_Name         VARCHAR(100) NOT NULL,
    Room_ID           INT NOT NULL,
    Purchase_Date     DATE NOT NULL,
    Current_Condition VARCHAR(7) NOT NULL CHECK (Current_Condition IN ('Good', 'Damaged')),
    CONSTRAINT fk_furniture_room FOREIGN KEY (Room_ID)
        REFERENCES Rooms(Room_ID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

### Visitor_Logs
```sql
CREATE TABLE Visitor_Logs (
    Log_ID          INT PRIMARY KEY,
    Visitor_Name    VARCHAR(150) NOT NULL,
    Contact_Number  VARCHAR(15) NOT NULL,
    ID_Proof_Type   VARCHAR(50) NOT NULL,
    ID_Proof_Number VARCHAR(100) NOT NULL UNIQUE,
    Host_Member_ID  INT NOT NULL,
    Entry_Time      TIMESTAMP NOT NULL,
    Purpose         VARCHAR(255) NOT NULL,
    CONSTRAINT fk_visitor_host FOREIGN KEY (Host_Member_ID)
        REFERENCES Members(Member_ID) ON UPDATE CASCADE ON DELETE RESTRICT
);
```

### Member_Movement_Logs
```sql
CREATE TABLE Member_Movement_Logs (
    Movement_ID INT PRIMARY KEY,
    Member_ID   INT NOT NULL,
    Exit_Time   TIMESTAMP NOT NULL,
    Entry_Time  TIMESTAMP,
    Purpose     VARCHAR(255) NOT NULL,
    CONSTRAINT chk_movement_time
        CHECK (Entry_Time > Exit_Time OR Entry_Time IS NULL),
    CONSTRAINT fk_movement_member FOREIGN KEY (Member_ID)
        REFERENCES Members(Member_ID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

### Fee_Structures
```sql
CREATE TABLE Fee_Structures (
    Fee_Type_ID   INT PRIMARY KEY,
    Fee_Name      VARCHAR(150) NOT NULL,
    Amount        DECIMAL(10,2) NOT NULL CHECK (Amount > 0),
    Academic_Year VARCHAR(20) NOT NULL
);
```

### Payments
```sql
CREATE TABLE Payments (
    Payment_ID            INT PRIMARY KEY,
    Member_ID             INT NOT NULL,
    Fee_Type_ID           INT NOT NULL,
    Payment_Date          DATE NOT NULL,
    Amount_Paid           DECIMAL(10,2) NOT NULL CHECK (Amount_Paid > 0),
    Payment_Status        VARCHAR(20) NOT NULL CHECK (Payment_Status IN ('Success', 'Failed')),
    Transaction_Reference VARCHAR(100) NOT NULL UNIQUE,
    CONSTRAINT fk_payment_member FOREIGN KEY (Member_ID)
        REFERENCES Members(Member_ID) ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_payment_fee FOREIGN KEY (Fee_Type_ID)
        REFERENCES Fee_Structures(Fee_Type_ID) ON UPDATE CASCADE ON DELETE RESTRICT
);
```

### Complaint_Types
```sql
CREATE TABLE Complaint_Types (
    Complaint_Type_ID INT PRIMARY KEY,
    Type_Name         VARCHAR(100) NOT NULL,
    Sub_Type          VARCHAR(100) NOT NULL
);
```

### Complaints
```sql
CREATE TABLE Complaints (
    Complaint_ID      INT PRIMARY KEY,
    Member_ID         INT NOT NULL,
    Complaint_Type_ID INT NOT NULL,
    Description       TEXT NOT NULL,
    Submission_Date   DATE NOT NULL,
    Resolved_Date     DATE,
    Status            VARCHAR(20) NOT NULL CHECK (Status IN ('Pending', 'In Progress', 'Resolved')),
    CONSTRAINT fk_complaint_member FOREIGN KEY (Member_ID)
        REFERENCES Members(Member_ID) ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_complaint_type FOREIGN KEY (Complaint_Type_ID)
        REFERENCES Complaint_Types(Complaint_Type_ID) ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT chk_resolution_logic
        CHECK (
            (Status = 'Resolved' AND Resolved_Date IS NOT NULL)
            OR Status IN ('Pending', 'In Progress')
        )
);
```
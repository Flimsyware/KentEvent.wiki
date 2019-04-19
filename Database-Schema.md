sqlite3 to make event table
```
    CREATE TABLE if not exists Event(
        ID INTEGER PRIMARY KEY AUTOINCREMENT,
        Name varchar(255) NOT NULL,
        UniversityID int NOT NULL,
        CreatorID int NOT NULL,
        Address TEXT NOT NULL,
        Description TEXT,
        StartTime time NOT NULL,
        EndTime time NOT NULL,
        Date date NOT NULL,
        CreationDate date NOT NULL,
        CreationTime time NOT NULL,
        Cost int,
        RoomNumber int,
        FOREIGN KEY (CreatorID) REFERENCES User(ID),
        FOREIGN KEY (UniversityID) REFERENCES University(ID)
    )

```
SQL to make university table
```
    CREATE TABLE if not exists University(
        ID INTEGER PRIMARY KEY AUTOINCREMENT,
        Name varchar(255) NOT NULL UNIQUE,
        Address varchar(255) NOT NULL UNIQUE
    )
```
SQL to make User table
``` 
    CREATE table if not exists User(
        ID INTEGER PRIMARY KEY AUTOINCREMENT,
        GoogleToken TEXT,
        UniversityID int,
        FirstName varchar(20),
        LastName varchar(20),
        Email varchar(50) NOT NULL UNIQUE,
        Password varchar(20),
        Role varchar(10) NOT NULL,
        Bio varchar(255),
        FOREIGN KEY (UniversityID) REFERENCES University(ID)
    )
```
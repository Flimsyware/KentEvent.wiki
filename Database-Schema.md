SQL to make event table
```
CREATE TABLE Event(
Name varchar(255) NOT NULL,
ID int NOT NULL,
UniversityID int NOT NULL,
CreatorID int NOT NULL,
Description varchar(1000),
StartTime time NOT NULL,
EndTime time NOT NULL,
Date date NOT NULL,
CreationDate date NOT NULL,
CreationTime time NOT NULL,
Cost int NOT NULL DEFAULT(0),
RoomNumber int,
PRIMARY KEY (ID),
FOREIGN KEY (CreatorID) REFERENCES User(ID),
FOREIGN KEY (UniversityID) REFERENCES University(ID)
);

```
SQL to make university table
```
CREATE TABLE University(
Name varchar(255) NOT NULL,
ID int NOT NULL,
Address varchar(255) NOT NULL
);
```
SQL to make User table
``` 
CREATE TABLE User(
ID int NOT NULL,
GoogleToken varchar(2000),
UniversityID varchar(20) NOT NULL,
LastName varchar(20),
FirstName varchar(20) NOT NULL,
Email varchar(50) NOT NULL,
Password varchar(20),
Role varchar(50),
Bio varchar(280)
PRIMARY KEY (ID),
FOREIGN KEY (UniversityID) REFERENCES University(ID)
);
```
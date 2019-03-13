SQL to make event table
```
CREATE TABLE Event(
ID int NOT NULL AUTO_INCREMENT,
Name varchar(255) NOT NULL,
UniversityID int NOT NULL,
CreatorID int NOT NULL,
Description varchar(1000),
StartTime time NOT NULL,
EndTime time NOT NULL,
Date date NOT NULL,
CreationDate date NOT NULL,
CreationTime time NOT NULL,
Cost int,
RoomNumber int,
PRIMARY KEY (ID),
FOREIGN KEY (CreatorID) REFERENCES User(ID),
FOREIGN KEY (UniversityID) REFERENCES University(ID)
);

```
SQL to make university table
```
CREATE TABLE University(
ID int NOT NULL AUTO_INCREMENT,
Name varchar(255) NOT NULL,
Address varchar(255) NOT NULL
);
```
SQL to make User table
``` 
CREATE TABLE User(
ID int NOT NULL AUTO_INCREMENT,
GoogleToken varchar(2000),
UniversityID varchar(20) NOT NULL,
LastName varchar(20),
FirstName varchar(20) NOT NULL,
Email varchar(50) NOT NULL,
Password varchar(20),
Role ENUM('Guest', 'Creator', 'Admin') NOT NULL,
Bio varchar(280)
PRIMARY KEY (ID),
FOREIGN KEY (UniversityID) REFERENCES University(ID)
);
```
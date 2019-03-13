SQL to make event table
```
CREATE TABLE Event(
Name varchar(255) NOT NULL,
ID int NOT NULL,
CreatorID int NOT NULL,
Description varchar(1000),
StartTime time NOT NULL,
EndTime time NOT NULL,
Date date NOT NULL;
CreationDate date NOT NULL,
CreationTime time NOT NULL,
Cost int NOT NULL DEFAULT(0),
RoomNumber int,
PRIMARY KEY (ID),
FOREIGN KEY (CreatorID) REFERENCES User(ID)
);
```
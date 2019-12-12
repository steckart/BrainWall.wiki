**Personal Data**

CREATE TABLE Personal Data (
UserID INTEGER Auto_increment,
first_name VARCHAR (100) NOT NULL,    
last_name  VARCHAR (100) NOT NULL, 
street VARCHAR (100) NOT NULL,
zip char(5) NOT NULL,
location VARCHAR(168) NOT NULL,
age DATE DEFAULT '1900-01-01',
primary key(UserID)
);


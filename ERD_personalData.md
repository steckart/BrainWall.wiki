**Personal Data Attributes**
<pre>
personalid int(11) Auto_INCREMENT,
first_name VARCHAR (100) NOT NULL,    
last_name  VARCHAR (100) NOT NULL, 
street VARCHAR (100) NOT NULL,
zip char(5) NOT NULL,
location VARCHAR(168) NOT NULL,
birth_date DATE DEFAULT '1900-01-01',
image blob,
user int(11),
phone varchar(20),
PRIMARY KEY(UserID)
FOREIGN KEY(user) REFERENCES user(userid)
</pre>

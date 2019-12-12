**Personal Data Attributes**
<pre>
UserID int(11) Auto_increment,
first_name VARCHAR (100) NOT NULL,    
last_name  VARCHAR (100) NOT NULL, 
street VARCHAR (100) NOT NULL,
zip char(5) NOT NULL,
location VARCHAR(168) NOT NULL,
birth_date DATE DEFAULT '1900-01-01',
image blob,
primary key(UserID)
</pre>

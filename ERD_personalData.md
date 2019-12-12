**Personal Data Attributes**
<pre>
personalid INT(11) Auto_INCREMENT,
first_name VARCHAR (100) NOT NULL,    
last_name VARCHAR (100) NOT NULL, 
street VARCHAR (100) NOT NULL,
zip CHAR(5) NOT NULL,
location VARCHAR(168) NOT NULL,
birth_date DATE DEFAULT '1900-01-01',
image BLOB,
phone VARCHAR(20),
PRIMARY KEY(USERID)
</pre>

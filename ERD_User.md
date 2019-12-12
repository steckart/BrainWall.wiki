## User Attribute
<pre>
userid int(11) AUTO_INCREMENT PRIMARY KEY
username varchar(60)
email varchar(255)
password varchar(255)
registry_date timestamp DEFAULT CURRENT_TIMESTAMP
roleid int(11)
FOREIGN KEY (roleid) REFERENCES role(roleid)  
</pre>

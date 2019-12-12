## Profile_Attribute
<pre>
profilid int(11) AUTO_INCREMENT PRIMARY KEY 
affenindex float(3,2)  NOT NULL
körpergroeße int (11) NOT NULL
klettergrad varchar (3) NOT NULL
user int (11) NOT NULL
FOREIGN KEY (user) REFERENCES user (userid) 
</pre>
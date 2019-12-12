## Profile_Attribute
<pre>
profilid int(11) AUTO_INCREMENT PRIMARY KEY 
affenindex float(3,2)  
körpergroeße int (11) 
klettergrad varchar (3) 
user int (11) 
FOREIGN KEY (user) REFERENCES user (userid) 
</pre>
## Profile_Attribute
<pre>
profile_id int(11) AUTO_INCREMENT PRIMARY KEY 
apeindex float(3,2)  NOT NULL
height int (11) NOT NULL
climbingscore varchar (3) NOT NULL
image BLOB
user int (11) NOT NULL
FOREIGN KEY (user) REFERENCES user (userid) 
</pre>
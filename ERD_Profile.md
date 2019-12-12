## Profile_Attribute
<pre>
profile_id int(11) AUTO_INCREMENT PRIMARY KEY 
monkeyindex float(3,2)  NOT NULL
height int (11) NOT NULL
climbingscore varchar (3) NOT NULL
user int (11) NOT NULL
FOREIGN KEY (user) REFERENCES user (userid) 
</pre>
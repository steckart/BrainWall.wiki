** Like Attributes**
<pre>
likeid INT(11) AUTO_INCREMENT, 
route INT (11),
vote VARCHAR (20), 
user INT (11),
PRIMARY KEY (likeid),
FOREIGN KEY (route) REFERENCES route(routeid),
FOREIGN KEY (user) REFERENCES user(userid) 
</pre>
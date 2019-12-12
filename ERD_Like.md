** Like Attributes**
<pre>
likeid INT(11) AUTO_INCREMENT, 
route INT (11) AUTO_INCREMENT,
vote VARCHAR (20), 
user INT (11),
PRIMARY KEY (likeid),
FOREIGN KEY (route),
FOREIGN KEY (user)
</pre>
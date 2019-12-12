<pre>
ratingid int(11) PRIMARY KEY AUTO_INCREMENT
route int(11)
rating varchar(50)
FOREIGN KEY(rating) REFERENCES scalerating(grade)
FOREIGN KEY(route) REFERENCES route(routeid)
</pre>
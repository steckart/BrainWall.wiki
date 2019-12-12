<pre>
ratingid int(11) PRIMARY KEY AUTO_INCREMENT
scale int(11)
route int(11)
rating varchar(50)
FOREIGN KEY(scale) REFERENCES scalerating(scaleid)
FOREIGN KEY(rating) REFERENCES scalerating(grade)
FOREIGN KEY(route) REFERENCES route(routeid)
</pre>
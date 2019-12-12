## Comment Attributes
<pre>
commentid int(11) PRIMARY KEY AUTO_INCREMENT
user int(11)
rating int(11)
route int(11)
comment text
comment_date timestamp DEFAULT CURRENT_TIMESTAMP
FOREIGN KEY(user) REFERENCES user(userid)
FOREIGN KEY(rating) REFERENCES rating(ratingid)
FOREIGN KEY(route) REFERENCES route(routeid)
</pre>
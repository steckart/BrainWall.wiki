# Routen Attribute:

<pre>
routeid int(11) AUTO_INCREMENT PRIMARY KEY
name varchar(60) NOT NULL
type varchar(60) NOT NULL

create_date timestamp DEFAULT CURRENT_TIMESTAMP

user int(11) NOT NULL
rating int(11) NOT NULL
location int(11) NOT NULL

FOREIGN KEY (user) REFERENCES user(userid)
FOREIGN KEY (rating) REFERENCES rating(ratingid)
FOREIGN KEY (location) REFERENCES location(locationid)

</pre>
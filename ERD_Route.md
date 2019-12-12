# Routen Attribute:

<pre>
routeid int(11) AUTO_INCREMENT PRIMARY KEY
name varchar(60) NOT NULL
city varchar(255) NOT NULL
zip char(5) NOT NULL
type varchar(60) NOT NULL

create_date timestamp DEFAULT CURRENT_TIMESTAMP

user int(11) NOT NULL
location int(11) NOT NULL
skale int(11) NOT NULL
setterrate int(11) NOT NULL
userrate int(11) NOT NULL

FOREIGN KEY (user) REFERENCES user(userid)
FOREIGN KEY (location) REFERENCES location(locationid)
FOREIGN KEY (skale) REFERENCES skale(skaleid)
</pre>
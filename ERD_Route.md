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

//Optional
_skale int(11) NOT NULL_
_setterrate int(11) NOT NULL_
_userrate int(11) NOT NULL_

FOREIGN KEY (user) REFERENCES user(userid)
FOREIGN KEY (location) REFERENCES location(locationid)
FOREIGN KEY (skale) REFERENCES skale(skaleid)
</pre>
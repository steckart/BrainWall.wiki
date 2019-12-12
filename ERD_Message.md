## Message Attributes
<pre>
messageid int(11) PRIMARY KEY AUTO_INCREMENT
from int(11) NOT NULL
to int(11) NOT NULL
subject varchar(200)
message text
message_date timestamp DEFAULT CURRENT_TIMESTAMP
FOREIGN KEY(from) REFERENCES user(userid)
FOREIGN KEY(to) REFERENCES user(userid)
</pre>
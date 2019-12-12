## UserLocation Attributes
<pre>
userid int(11) PRIMARY KEY
locationid int(11) PRIMARY KEY
FOREIGN KEY(userid) REFERENCES user(userid)
FOREIGN KEY(locationid) REFERENCES location(locationid)
</pre>

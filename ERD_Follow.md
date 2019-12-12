## Follow Attributes
<pre>
follower int(11) PRIMARY KEY
subject int(11) PRIMARY KEY
FOREIGN KEY(follower) REFERENCES user(userid)
FOREIGN KEY(subject) REFERENCES user(userid)
</pre>
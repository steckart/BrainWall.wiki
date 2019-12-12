## ScaleRating Attributes
<pre>
scaleid int(11) PRIMARY KEY
grade varchar(50)
sequence int(11) PRIMARY KEY
FOREIGN KEY(scaleid) REFERENCES scale(scaleid)
</pre>
## Token Attribute
<pre>tokenid int(11) AUTO_INCREMENT PRIMARY KEY
token varchar(200)
token_date timestamp DEFAULT CURRENT_TIMESTAMP
user int(11)
FOREIGN KEY (user) REFERENCES user (userid)</pre>
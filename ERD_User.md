## User Attribute
<pre>
userid int(11) AUTO_INCREMENT PRIMARY KEY
username varchar(60) UNIQUE NOT NULL
email varchar(255) UNIQUE NOT NULL
password varchar(255) NOT NULL
registry_date timestamp DEFAULT CURRENT_TIMESTAMP
profile int(11) NOT NULL
personal_data int(11) NOT NULL
role int(11) NOT NULL
design int(11) NOT NULL
FOREIGN KEY (role) REFERENCES role(roleid)
FOREIGN KEY (profile) REFERENCES profile(profileid)
FOREIGN KEY (personal_data) REFERENCES personal_data(personalid)
FOREIGN KEY (design) REFERENCES design(designid)  
</pre>

## User Attribute
<pre>
userid int(11) AUTO_INCREMENT PRIMARY KEY
username varchar(60)
email varchar(255)
password varchar(255)
registry_date timestamp DEFAULT CURRENT_TIMESTAMP
profile int(11)
personal_data int(11)
role int(11)
design int(11)
FOREIGN KEY (role) REFERENCES role(roleid)
FOREIGN KEY (profile) REFERENCES profile(profileid)
FOREIGN KEY (personal_data) REFERENCES personal_data(personalid)
FOREIGN KEY (design) REFERENCES design(designid)  
</pre>

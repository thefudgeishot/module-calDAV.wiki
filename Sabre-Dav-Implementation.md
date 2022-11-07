# Sabre/Dav accounts

[Sabre/dav](https://github.com/sabre-io/dav) handles calDAV accounts for use of features with the calDAV protocol. The challenge being syncing accounts between [gibbonedu/core](https://github.com/GibbonEdu/core) and sabre/dav. 

All information here is summarized from the [sabre wiki](https://sabre.io/dav/).

Sabre accounts are a combination of two databases, `users.sql` and `principals.sql`. 

`users.sql` holds the user information with a | username | field and a | digesta1 | field.

The | username | field holds the username in plain text

The | digesta1 | field is hashed and is comprised of three features, the username, the realm and the password. 

`principals.sql` holds the user permissions with a | uri | field that is formatted like `principals/| username |/| permission |'
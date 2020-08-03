$ sudo adduser [username]
### 1-Add the group. Replace devGroup in these examples to a group name you’ll remember:
groupadd devGroup

###  2-Add the user to the group and specify a new home directory for the user:
usermod -g devGroup -d /var/www/html/example.com exampleUser
sudo deluser --remove-home ubuntu
# Building & Running the Project on Localhost

## Requirements:
- Flask for Python3.x
- MySQL database
- MySQL Connector for Python3.x

After you clone the repository, the first thing you should do is to open the "db.yaml" file and fill in the _mysql_user_ and _mysql_password_ fields with the MySQL user, that you want to use and the corresponding password. Then you save the .yaml file.

## Linux Users:
1) Open up a Terminal and execute the following commands: 
`export FLASK_APP
flask run`
If everything goes right, a link to your localhost shoud appear in the console.
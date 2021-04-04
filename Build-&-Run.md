# Building & Running the Project on Localhost

## Requirements:
- Flask for Python3.x                   (https://flask.palletsprojects.com/en/1.1.x/installation/)
- MySQL database                        (https://www.mysql.com/downloads/)
- MySQL Connector for Python3.x         (https://dev.mysql.com/downloads/connector/python/)

After you clone the repository, the first thing you should do is to open the "db.yaml" file and fill in the _mysql_user_ and _mysql_password_ fields with the MySQL user, that you want to use and the corresponding password. Then you save the .yaml file.  
Create a database with the name "SportsEventer".

## Windows and Linux Users:
1) In the folder, where the project is, create a file and name it "db.yaml". Format the file in exactly this way:   
```
mysql_host: 'localhost'
mysql_user: '*your user*'
mysql_password: '*your pasword*'
mysql_db: 'SportsEventer'
```  
And then save it.  
  
2) Open up a Terminal and execute the following commands:   
`export FLASK_APP`  
`flask run`  
If everything goes right, a link to your localhost should appear in the Terminal.
# Building & Running the Project on Localhost

## Requirements:
- Python 3.x                            (https://www.python.org/downloads/)
- Flask for Python3.x                   (https://flask.palletsprojects.com/en/1.1.x/installation/)
- MySQL database                        (https://www.mysql.com/downloads/)
- MySQL Connector for Python3.x         (https://dev.mysql.com/downloads/connector/python/)  
- PyYAML                                (https://pypi.org/project/PyYAML/)
- Werkzeug                              (https://pypi.org/project/Werkzeug/)


1) Clone the repository on your machine.   
2) In the folder, where the project is, create a file and name it "db.yaml". Format the file in exactly this way:   
```
mysql_host: 'localhost'
mysql_user: '*your user*'
mysql_password: '*your pasword*'
mysql_db: 'SportsEventer'
```  
And then save it.   

3) Copy the code that is in the 'database.sql' file and paste it in a MySQL Terminal.

4) Open up a Terminal and execute the following commands:

(LINUX)   
`export FLASK_APP`  
`flask run`  

(WINDOWS)  
`python -m flask run`

If everything goes right, a link to your localhost should appear in the Terminal.
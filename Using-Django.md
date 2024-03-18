**Creating and Using Virtual Environment**
* For this project, it is best to make a virtual environment to contain all the packages needed for the project without worrying about their install path.
* _Please make sure you make this outside of the directory that contains your .git file_
1. python -m venv venv-name _(I personally call mine 'djangoenv')_
2. venv-name/Scripts/activate _(Activates your virtual environment)_
3. pip install django _(Allows us to use django)_
4. pip install pillow _(Allows us to use images)_
5. pip install psycopg2 _(Allows us to use postgresql)_
6. pip install django-mptt
7. pip install django-mptt-admin
8. deactivate _(Deactivates your virtual environment when you no longer need it)_

**Installing PostgreSQL & PGAdmin4**
* (PostgreSQL) https://www.enterprisedb.com/downloads/postgres-postgresql-downloads _(uncheck stackbuilder when installing)_
* (PGAdmin4) https://www.pgadmin.org/download/pgadmin-4-windows/ _(set password to 'password')_

**Locally Running Django Webserver**
* python manage.py runserver

**Creating a New Django App**
* python manage.py startapp app_name

**WIP: Creating DB in PGAdmin4** _THIS ONLY NEEDS TO BE DONE ONCE ON YOUR PC_
1. Open PGAdmin4
2. Select 'Servers'
3. Right-click 'Databases'
4. Select 'Create'
5. Enter name as 'shoebae_db'
6. That's all there, but this is where tables will be stored for the website, but since we are not deployed, you have to just locally make the db.

**WIP: URLs, Views, Models, Static, Apps, Using PGAdmin4**
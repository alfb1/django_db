Source code from :

https://docs.djangoproject.com/en/6.0/topics/db/examples/many_to_many/


Create the project :

django-admin startproject myDbProject many_to_many_prj

cd many_to_many_prj

create a new project :

python manage.py startapp mtmApp

in myDbProject/settings.py, add the project mtmApp:

INSTALLED_APPS = [
    'mtmApp',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

in command prompt create de migrations file :

many_to_many_prj>python manage.py makemigrations

run sqlmigrate command with you want to see the generated sql :

many_to_many_prj>python manage.py sqlmigrate mtmApp 0001

create the tables with migrate command :

many_to_many_prj>python manage.py migrate

follow the article with the shell command :

many_to_many_prj>python manage.py shell




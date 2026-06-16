# E_Commerce_Backend
First we create a folder project_e_commerece to store our project files using 
```
mkdir project_e_commerce
```
then we install uv (a new python project manager written in rust)
(Linux)
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
or
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
(On Arch linux install uv simply using)
```
sudo pacman -S python-uv
```
Now, we initialize our project folder using uv then create a virtual environment. We can use specific version of python using
'uv python list' then use that specific version with our project venv. Here, we're using beta 3.15.
```
cd project_e_commerce
uv init
uv python list
uv python install 3.15
uv venv --pyton 3.15
```
To initialize the virtual environment we created, activate it using:
```
source .venv/bin/activate
```
As python and django are developing rapidly, it gets harder to shift to a newer version as many functions can get depreciated with time.
Thus, we use virtual environment so that our project runs on any specific version we started. And we can move and adjust our code to newer version with our pace.
Now, After creating virtual environment we add django in it.
```
uv add django
```
This adds django backend to our project.
Now, lets create our app directory using django as backend.
```
django-admin startproject eStore eManager
```
here, django-admin is a command provided by django framework, startproject is an argument used by it which creates an app basic skeleton.
eStore is our subdirectory of eManager.
From eManager we'll manage our operation.
As of now, our directory structure should look like this from root directory:
```
.
└── project_e_commerce
    ├── eManager
    │   ├── db.sqlite3
    │   ├── eStore
    │   │   ├── asgi.py
    │   │   ├── __init__.py
    │   │   ├── __pycache__
    │   │   │   ├── __init__.cpython-315.pyc
    │   │   │   ├── settings.cpython-315.pyc
    │   │   │   ├── urls.cpython-315.pyc
    │   │   │   └── wsgi.cpython-315.pyc
    │   │   ├── settings.py
    │   │   ├── urls.py
    │   │   └── wsgi.py
    │   └── manage.py
    ├── main.py
    ├── pyproject.toml
    ├── README.md
    └── uv.lock
```
or from project_e_commerce it should look like this:
```
.
├── eManager
│   ├── db.sqlite3
│   ├── eStore
│   │   ├── asgi.py
│   │   ├── __init__.py
│   │   ├── __pycache__
│   │   │   ├── __init__.cpython-315.pyc
│   │   │   ├── settings.cpython-315.pyc
│   │   │   ├── urls.cpython-315.pyc
│   │   │   └── wsgi.cpython-315.pyc
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   └── manage.py
├── main.py
├── pyproject.toml
├── README.md
└── uv.lock
```
To quickly check if our project was successfully initialized, start a server and open server in browser.
```
cd eManager
python manage.py runserver
```
You should see like this, for now ignore the warnings and migrations. We'll cover later.
```
(project_e_commerce) aayam422h@legion:~/backend/project_e_commerce/eManager$ python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
June 16, 2026 - 17:49:48
Django version 6.0.6, using settings 'eStore.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/6.0/howto/deployment/
```
We have our server runnung on port 8000. Copy the deployment server link and openup in browser
```
http://127.0.0.1:8000/
```
You should see it opens django site with "The install worked successfully! Congratulations!" on a rocket taking off page.
close the server for now using ```CTRL + C```
Now, lets create our app core where we manage an specific feature or area of our store. 
```
python manage.py startapp siteCore
```
This is different from startproject. Think of it as startproject is an entire shopping mall and startapp is a one specific shop inside that mall.
Now, we have our structure from project_e_commerce folder as:
```
.
├── eManager
│   ├── db.sqlite3
│   ├── eStore
│   │   ├── asgi.py
│   │   ├── __init__.py
│   │   ├── __pycache__
│   │   │   ├── __init__.cpython-315.pyc
│   │   │   ├── settings.cpython-315.pyc
│   │   │   ├── urls.cpython-315.pyc
│   │   │   └── wsgi.cpython-315.pyc
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── manage.py
│   └── siteCore
│       ├── admin.py
│       ├── apps.py
│       ├── __init__.py
│       ├── migrations
│       │   └── __init__.py
│       ├── models.py
│       ├── tests.py
│       └── views.py
├── main.py
├── pyproject.toml
├── README.md
└── uv.lock
```
 

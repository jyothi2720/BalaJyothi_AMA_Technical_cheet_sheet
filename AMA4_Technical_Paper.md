# AMA4 Technical Paper

1. What is http request?
2. What is a secret key?
3. What is the use of urls.py?
4. What is use of views.py ?
5. Some of the methods of http?
6. What is the purpose of manage.py?
7. Diff between http and https?
8. what is the database used by django by default?
9. what is models.py ?
10. What is django?
11. What is module?

## 1. What is http request?

An HTTP request is a message sent by a client (browser, app) to a server asking for data or to perform an action.

**Simple example:**
``` http
www.google.com
```

**Your browser sends an HTTP request to Google’s server asking:**

“Please give me the Google homepage.”

## 2. What is a secret key?

A secret key is a random, secure string used by Django to:

* Protect sessions

* Encrypt cookies

* Secure passwords

* Prevent hacking

**Found in:**
``` python
settings.py
SECRET_KEY = 'abc123...'
```
* Never share it publicly
* Should not be pushed to GitHub

## 3. What is the use of urls.py?

urls.py is used to map URLs to views.

**Example:**
``` python
path('login/', views.login)
```

**This means:**

* When user visits /login/

* Django calls login() function

It acts like a traffic controller for your website.

## 4. What is use of views.py ?

views.py contains logic of your application.

**Example:**
``` python
def home(request):
    return HttpResponse("Hello World")
```

**It decides:**

* What data to show

* What response to send

## 5. Some of the methods of http?

## HTTP Methods

| Method | Purpose          |
|--------|------------------|
| GET    | Fetch data       |
| POST   | Send data        |
| PUT    | Update data      |
| DELETE | Delete data      |
| PATCH  | Partial update   |

## 6. What is the purpose of manage.py?

manage.py is a command-line tool used to manage Django projects.

**Common commands:**
``` bash
python manage.py runserver
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```
**It helps in:**

* Running server

* Managing database

* Creating admin users

## 7. Diff between http and https?

| HTTP            | HTTPS               |
|-----------------|---------------------|
| Not secure      | Secure              |
| Data is plain text | Data is encrypted |
| Uses port 80    | Uses port 443       |
| Can be hacked   | Safe                |


## 8. what is the database used by django by default?

**By default, Django uses:**

SQLite

**Found in:**
``` python
settings.py
DATABASES
```

**Why SQLite?**

* Lightweight

* No setup needed

* Best for beginners

## 9. what is models.py ?

models.py defines database structure.

Each model = one database table.

**Example:**
``` python
class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
```
Django automatically converts this into SQL tables.

## 10. What is Django?

Django is a high-level Python web framework used to build web applications quickly and securely.

**Features:**

* Follows MVT architecture

* Built-in admin panel

* Secure (CSRF, XSS protection)

* Fast development

Used by: Instagram, Mozilla, Disqus

## 11. What is module?

A module is a file that contains:

* Variables

* Functions

* Classes

**Example:**
``` python
math.py
```

**Use it like:**
``` python
import math
print(math.sqrt(16))
```
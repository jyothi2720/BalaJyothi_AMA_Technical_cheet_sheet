# AMA5_Technical_Papere

1. What are migration files in django?
2. What is client server architecture?
3. What is objhect models in django?
4. Why do we use template used for in djnago?
5. What is urls.py in django?
6. What is models.CASCADE in django?
7. What is static files?
8. What is view in django?
9. What is http request?
10. What is join in SQL?


## 1. What are migration files in Django?

Migration files keep track of changes in models and apply them to the database.

**Example:**

If you add a new field age to a User model, Django creates a migration file to add that column in the database.

## 2. What is client server architecture?

It is a system where a client requests data and a server responds.

**Example:**

Browser (client) → requests a website

Django server → sends HTML page

## 3. What is objhect models in django?

Models are Python classes that represent database tables.

**Example:**

``` python
class Movie(models.Model):
    title = models.CharField(max_length=100)
```

Here, Movie is a table and title is a column.

## 4. Why do we use template used for in djnago?

Templates are used to show dynamic data in HTML.

**Example:**

**Showing a username on a webpage:**
```html
<h1>Welcome {{ username }}</h1>
```

## 5. What is urls.py in django?

urls.py connects a URL to a view.

**Example:**

``` python
path('home/', views.home)
```

When user visits /home/, home view runs.

## 6. What is models.CASCADE in django?

CASCADE deletes related data automatically.

**Example:**

If a user is deleted, all their posts are deleted too.

## 7. What is static files?

Static files are files used for design and styling.

**Examples:**

* CSS → design

* JS → actions

* Images → pictures

## 8. What is view in django?

A view handles the request and response.

**Example:**

``` python
def home(request):
    return HttpResponse("Hello")
```

This shows “Hello” in browser.

## 9. What is http request?

An HTTP request is sent by the client to ask data from the server.

**Example:**

* GET → get a webpage

* POST → submit a form

## 10. What is join in SQL?

JOIN is used to combine data from multiple tables.

**Example:**

Users table + Orders table → show user orders
``` sql
SELECT * FROM users JOIN orders ON users.id = orders.user_id;
```

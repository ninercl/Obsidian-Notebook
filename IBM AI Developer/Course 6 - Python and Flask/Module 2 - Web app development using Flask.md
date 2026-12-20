[[Flask]]

Python libraries and frameworks

- Request library sends HTTP requests
- BeautifulSoup scrapes web pages
- SQLAlchemy is a SQL toolkit
- PyTest us a testing framework

Framework: Predefined structures for application development. Provides a set of guidelines for application development. Example: Django, Flask, and Web2Py

![[Pasted image 20261109230236.png]]

>[!tip] Important
>Framework enables you to build the complete application while libraries aid with specific functionality.

---
Introduction to Flask
[[flask]] #flask

- Flask is a micro web framework


![[Pasted image 20261110003053.png]]

![[Pasted image 20261110003131.png]]

![[Pasted image 20261110005315.png]]

![[Pasted image 20261110005356.png]]

![[Pasted image 20261110005438.png]]

---
Deploying web apps using flask

![[Pasted image 20261110234815.png]]

![[Pasted image 20261110234850.png]]

---

# Decorators in Flask

Estimated time needed: **10** minutes

## Objectives

After reading this page, you will be able to:

1. Understand what are decorators
2. Understand the two kind of decorators you come across in a python application.
3. When and how to use the decorators.

### What are decorators

Decorators are functions that modify or extend the behavior of another function or class without modifying its source code.

## Method decorators

Let's say we have a python code where we want all the output to be in JSON format. It doesn't make sense to include code for these in each of the methods as it makes the lines of code redundant. In such cases, we can handle this with a decorator.

python

```python
def jsonify_decorator(function):
    def modifyOutput():
        return {"output":function()}
    return modifyOutput

@jsonify_decorator
def hello():
    return 'hello world'

@jsonify_decorator
def add():
    num1 = input("Enter a number - ")
    num2 = input("Enter another number - ")
    return int(num1)+int(num2)

print(hello())
print(add())
```

A decorator is a function that modifies or extends the behavior of another function. A wrapper function is commonly used inside a decorator to add that behavior. In the above code sample, `jsonify-decorator` is the decorator method. We have added this decorator to `hello()` and `add()`. The output of these method calls will now be wrapped and decorated with the jsonify_decorator.

The output of invoking the above python code will be:

![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0222EN-SkillsNetwork/labs/module_1/images/decorated_output.png)

As you can see the method call has been wrapped with the decorator. The coder has a free will to choose the name of the decorator. Here the name chosen is `jsonify_decorator`.

## Route Decorators

You may have observed when you visit any domain you have the root and then have other end-points you can access. See the examples below.

`https://mydomain.com/`

`https://mydomain.com/about`

`https://mydomain.com/register`

We will look at creating these endpoints when we will create a web application using the flask module in the labs that will follow.

But to define these endpoints in Python we use what we call **Route Decorators**.

![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0222EN-SkillsNetwork/labs/module_1/images/route_decorator.png)

**@app.route("/")** is a Python decorator that Flask provides to assign URLs in our app to functions easily. You can easily tell that the decorator is telling our @app that whenever a user visits our application's domain, in our case, execute the `home()` function.

We can handle multiple routes with a single function by just stacking additional route decorators above the method which should be invoked when the route is called. The following is a valid example of serving the same "Hello World!" message for 3 separate routes:

ruby

```
@app.route("/")
@app.route("/home")
@app.route("/index")
def home():
    return "Hello World!"
```

The `route()` decorator accepts a `methods` parameter, which can be used to specify the HTTP methods supported by the route. We will learn about this in the later sections.

The route decorator can also be more specific. For example, to get the details of a user whose userId is U0001, you may go to `http://mydomain.com/userdetails/U0001`. It doesn't make sense to define a different route for each user you may be dealing with. In such cases, we define the route like this.

ruby

```
@app.route("/userdetails/<userid>")
def getUserDetails(userid):
    return "User Details for  "+userid
```

---
Flask basic Applications and Routes

 ![[Pasted image 20261111002256.png]]

---
Request and Response Objects

![[Pasted image 20261112001511.png]]

![[Pasted image 20261112001648.png]]

![[Pasted image 20261112001814.png]]

---
Dynamic Routes

![[Pasted image 20261112002016.png]]

![[Pasted image 20261112002049.png]]

![[Pasted image 20261112002149.png]]

---
Error Handling

- Every response contains athree-digit integer status code
- Valid response from 100 to 599

![[Pasted image 20261112233920.png]]

- Flask automatically returns 20 by default when a string or dict is returned
- 200 also return when jsonify() method is used 

![[Pasted image 20261112234038.png]]

![[Pasted image 20261112234114.png]]

![[Pasted image 20261112234159.png]]

---
# CRUD Operations using Additional Features in Flask

![cognitiveclass.ai logo](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMSkillsNetwork-GPXX0INQEN/IDSN-logo.png)

**Estimated time needed:** 15 minutes

## Overview

**Create, Read, Update**, and **Delete** (CRUD) are basic functions that any application with a database must perform. To effectively implement the CRUD operations, you will need to manage different HTTP methods, such as `GET` and `POST` requests. A `GET` request is generally used to retrieve or read data and is often used to display a form. A `POST` request is commonly used to send data to create or update data. An example of a POST request is form submission.

This reading aims to introduce you to additional features of Flask, focusing on the CRUD functions. You will also learn how these functions are interrelated and how they utilize the different HTML files, dynamic routes, and various HTTP methods.

## Objectives

In this reading, you will:

- **Access form data** to capture user inputs with `flask.request.form` in `POST` requests
    
- Control user navigation: using the Flask's `redirect` function
    
- **Generate URLs dynamically** using `url_for` to create adaptable URLs in your Flask application
    
- **Manage different HTTP request types** to design flexible routes that respond to various HTTP request types
    
- **Implement CRUD operations** for data management in a Flask app
    

Note: Each section includes relevant code examples and explanations to enhance your understanding of the crucial Flask features.

## Accessing Form Data with flask.request.form

You can use `flask.request.form` to access form data that a user has submitted via a `POST` request. For instance, this feature can be used if you have a login form with username and password fields.

In your HTML file, you might have a form like this:

html

```
<form method="POST" action="/login">
    <input type="text" name="username">
    <input type="password" name="password">
    <input type="submit" value="Submit">
</form>
```

The Python code to access the username and password will be as follows:

ruby

```
from flask import request

@app.route('/login', methods=['POST'])
def login():
    username = request.form['username']
    password = request.form['password']
    # process login here
```

## Redirecting to a URL with flask.redirect

Flask provides a function called flask.redirect to guide users to different webpages (or endpoints). The flask.redirect function can be useful in several scenarios. For example, you can use the flask.redirect function to redirect a user to a **login** page when they try to access a restricted **admin** page.

Python code:

ruby

```
from flask import redirect

@app.route('/admin')
def admin():
    return redirect('/login')
```

## Generating Dynamic URLs with flask.url_for

The `flask.url_for` function dynamically generates URLs for a given endpoint. Dynamically generating URLs can be particularly useful when the URL for a route is altered. The `flask.url_for` function automatically updates the URL throughout your templates or code, minimizing manual work. For example, consider the scenario where a user is trying to access the **admin** page and must be redirected to the **login** page. In this scenario, `url_for('login')` will retrieve the URL for the **login** page from the existing routes.

Python code:

ruby

```
from flask import url_for

@app.route('/admin')
def admin():
    return redirect(url_for('login'))

@app.route('/login')
def login():
    return "<Login Page>"
```

## Handling different HTTP request types

Flask allows you to define routes to manage different types of HTTP requests. You can define the route with both the access methods, GET and POST, and in the function description, define the use cases for both methods.

Python code:

ruby

```
@app.route('/data', methods=['GET', 'POST'])
def data():
    if request.method == 'POST':
        # process POST request
    if request.method == 'GET':
        # process GET request
```

In the HTML file, you will add a form that allows both `GET` and `POST` requests:

html

```html
<!-- For POST -->
<form method="POST" action="/data">
    <!-- Your input fields here -->
    <input type="submit" value="Submit">
</form>

<!-- For GET -->
<a href="/data">Fetch data</a>
```

In the last example, the `/data` route accepts both `GET` and `POST` requests. The type of the request can be checked using `flask.request.method`.

## CRUD operations

The CRUD operations represent the four basic functions that you require to interact with any persistent storage, such as a database. In web development, the CRUD operations often correspond to HTTP methods.

### **Create operation**

Creating data often involves presenting a form to the user to gather the information that you want to store in the database as a new record. In Flask, this data is accessed using `flask.request.form`.

HTML form for creating data:

html

```
<form method="POST" action="/create">
    <input type="text" name="name">
    <input type="submit" value="Create">
</form>
```

Python code:

ruby

```
@app.route('/create', methods=['GET', 'POST'])
def create():
    if request.method == 'POST':
        # Access form data
        name = request.form['name']
        # Create a new record with the name
        record = create_new_record(name)  # Assuming you have this function defined
        # Redirect user to the new record
        return redirect(url_for('read', id=record.id))
    # Render the form for GET request
    return render_template('create.html')
```

### Read operation

Reading data involves accessing the data and presenting it to the user. To access specific entries, the request needs to go with specific IDs. Therefore, you will need to pass the ID as an argument to the function. The following example shows that the ID can be accessed from the route.

Python code:

ruby

```
@app.route('/read/<int:id>', methods=['GET'])
def read(id):
    # Get the record by id
    record = get_record(id)  # Assuming you have this function defined
    # Render a template with the record
    return render_template('read.html', record=record)
```

### Update operation

Updating data requires the process of accessing specific entries, like the **Read** operation, and involves giving new data to the concerned parameter, like the **Create** operation. Therefore, the route should access the ID and contain both access methods.

Sample HTML form for updating data:

html

```
<form method="POST" action="/update/{{record.id}}">
    <input type="text" name="name" value="{{record.name}}">
    <input type="submit" value="Update">
</form>
```

Python code:

ruby

```
@app.route('/update/<int:id>', methods=['GET', 'POST'])
def update(id):
    if request.method == 'POST':
        # Access form data
        name = request.form['name']
        # Update the record with the new name
        update_record(id, name)  # Assuming you have this function defined
        # Redirect user to the updated record
        return redirect(url_for('read', id=id))
    
	# Render the form for GET request with current data
    record = get_record(id)  # Assuming you have this function defined
    return render_template('update.html', record=record)
```

### Delete operation

Deleting data involves removing a record based on its ID. The Delete operation will typically require the ID to be passed, as reported by the HTML page, in the form of an argument to the function.

Sample HTML form for deleting data:

html

```
<form method="POST" action="/delete/{{record.id}}">
    <input type="submit" value="Delete">
</form>
```

Python code:

ruby

```
@app.route('/delete/<int:id>', methods=['POST'])
def delete(id):
    # Delete the record
    delete_record(id)  # Assuming you have this function defined
    # Redirect user to the homepage
    return redirect(url_for('home'))
```

## Author(s)

[Vicky Kuo](https://author.skills.network/instructors/vicky_kuo)

## Additional Contributor

[Abhishek Gagneja](https://author.skills.network/instructors/abhishek_gagneja "Abhishek Gagneja")

## Changelog

|Date|Version|Changed by|Change Description|
|---|---|---|---|
|2023-07-24|2.0|Steve Hord|QA pass with edits|
|2023-07-20|1.0|Vicky Kuo|Initial version created|
***Flask*** is a *microframework* for creating web applications in Python.

## Routing
Requests from different URLs can be directed to different *endpoints* in in the process called *routing*.

To add a *route* we have to create a decorator before declaring a function declaration like so:

```
@app.route('/')

@app.route('/home')

def home():

  return 'Hello, World!'
```

One function can have *multiple* routs.

## Render HTML
We can have our `return` return an HTML page.

## Variable Rules
Dynamic URLs. We can Use Dynamic URLs just by replacing parts of our route with variable names inside `<>`. Example:
```
@app.route('/orders/<user_name>/<int:order_id>')  
def orders(user_name, order_id):  
    return f'<p>Fetching order #{order_id} for {user_name}.</p>'
```
We can optionally *enforce the variable type* being accepted using the following syntax: `<converter:variable_name>`. The possible convertor types are: `string` (doesn't accept slashes), `int`, `float`, `path` (like a string but accepts slashes), `uuid`.

## How to use Flask?
1. import Flask module: `from flask import Flask`
2. create the Flask object called `app`: `app = Flask(__name__)`


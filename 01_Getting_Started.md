# Learning Flask

1. Creating a virtual env
    python3 -m venv my_env

2. Activating the environment
    source my_env/bin/activate

3. Deactivating the environment
    deactivate

4. Installing flask module
    pip install flask

5. To list down the installed/present libraries in a created env
    pip list

6. To set the environment variable
    Linux/Mac - export FLASK_APP=flaskblog.py
    Windows   - set FLASK_APP=flaskblog.py

7. To list down the enviroment variables
    env

8. What is decorator here in flask @app.route?
    Way to add additional functionality to existing functions

9. Now we are done with setting the env varible we can run the flask app using below command:
    flask run

10. Access the flask app on 
    http://127.0.0.1:5000

11. To set the debug environment to 1 we can follow below command
    Linux/Mac - export FLASK_DEBUG=1

12. print(__name__) this will print the module name in our case i.e. flaskblog

13. If script is run directly then __name__ value will be __main__.
    If script is getting imported in other script the __name__ will be flaskblog i.e. module name.    

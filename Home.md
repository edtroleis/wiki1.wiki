# Python Usage Example

This document provides an example of how to set up and use a basic Python application.

## Prerequisites

- Install [Python](https://www.python.org/) (version 3.7 or higher recommended).
- Install [pip](https://pip.pypa.io/en/stable/) (comes with Python).

## Setting Up the Project

1. Create a new directory for your project:
   ```bash
   mkdir my-python-app
   cd my-python-app
   ```

2. Create a virtual environment:
   ```bash
   python3 -m venv venv
   ```

3. Activate the virtual environment:
   - On Linux/macOS:
     ```bash
     source venv/bin/activate
     ```
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```

4. Install dependencies (e.g., Flask):
   ```bash
   pip install flask
   ```

## Writing the Application

1. Create a file named `app.py`:
   ```python
   # app.py
   from flask import Flask

   app = Flask(__name__)

   @app.route('/')
   def home():
       return "Hello, Python!"

   if __name__ == '__main__':
       app.run(debug=True)
   ```

2. Run the application:
   ```bash
   python app.py
   ```

3. Open your browser and navigate to `http://127.0.0.1:5000`. You should see the message **Hello, Python!**.

## Project Structure

```
my-python-app/
├── app.py
├── venv/
└── requirements.txt
```

## Additional Tips

- Save dependencies to `requirements.txt`:
  ```bash
  pip freeze > requirements.txt
  ```

- Install dependencies from `requirements.txt`:
  ```bash
  pip install -r requirements.txt
  ```

## Resources

- [Python Documentation](https://docs.python.org/3/)
- [Flask Documentation](https://flask.palletsprojects.com/)

[Index](https://github.com/edtroleis/wiki-index/wiki)
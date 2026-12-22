# flask-example

A minimal web app developed with [Flask](http://flask.pocoo.org/) framework. 

The main purpose is to introduce how to implement the essential elements in web application with Flask, including

- URL Building

- Authentication with Sessions

- Template & Template Inheritance

- Error Handling

- Integrating with *Bootstrap*

- Interaction with Database (SQLite)

- Invoking static resources

For more basic knowledge of Flask, you can refer to [a tutorial on Tutorialspoint](https://www.tutorialspoint.com/flask/).


## How to Run

- Step 1: Make sure you have Python

- Step 2: Install the requirements: `pip install -r requirements.txt`

- Step 3: Go to this app's directory and run `python app.py`



## Details about This Toy App

There are three tabs in this toy app

- **Public**: this is a page which can be accessed by anyone, no matter if the user has logged in or not.

- **Private**: Only logged-in user can access this page. Otherwise the user will get a 401 error page.

- **Admin Page**: This part is only open to the user who logged in as "Admin". In this tab, the administrator can manage accounts (list, delete, or add).


A few accounts were set for testing, like ***admin*** (password: admin), ***test*** (password: 123456), etc. You can also delete or add accounts after you log in as ***admin***.



## References

- http://flask.pocoo.org/

- https://www.tutorialspoint.com/flask/



## Credict
Image private.jpg: https://commons.wikimedia.org/wiki/File:(315-365)_Locked_(6149414678).jpg

Image public.jpg: https://commons.wikimedia.org/wiki/File:Drown%3F!_(131380682).jpg


---------------------------------------------------------------------------------------------------

## Docker Deployment (Cloud Intern Assignment)

This section documents the Docker deployment implementation.

### Steps Performed

1. Forked and cloned the Flask application repository.
2. Installed the required dependencies.
3. Created a custom Dockerfile.
4. Built the Docker image.
5. Ran the Flask application inside a Docker container.
6. Verified the application through a web browser.

### Docker Commands

**Build Image**
```bash
docker build -t flask-app .
```

**Run Container**
```bash
docker run -d -p 5000:5000 --name flask-container flask-app
```

**Verify Container**
```bash
docker ps
```

### Docker Configuration

- Base Image: Python 3.8 Slim
- Application Port: 5000
- Image Name: flask-app
- Container Name: flask-container

### Issues and Resolutions

- Jinja2 import compatibility issue: Resolved by installing Jinja2 3.0.3.
- Itsdangerous import compatibility issue: Resolved by installing version 2.0.1.

### Result

Successfully built the Docker image, started the container, and verified the Flask application at `http://localhost:5000`.

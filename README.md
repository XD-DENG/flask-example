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

## How to Run (Docker way)
This app has been containerized using Docker. You can run it easily on any machine without worrying about dependencies.
## Prerequisites for Docker

Before running the app using Docker, make sure you have the following installed:

1. **Git** – to clone or fork the repository  
   - [Download Git](https://git-scm.com/downloads)

2. **Docker** – to build and run containers  
   - [Download Docker](https://www.docker.com/get-started)

3. **Docker Compose** – to run multi-container apps (usually comes with Docker Desktop)  
   - [Install Docker Compose](https://docs.docker.com/compose/install/)

### Steps to Run the App

1. **Clone or fork the repository:**
```bash
git clone https://github.com/your-username/your-repo.git

cd your-repo
```

2. **Build and start containers:**
```bash
docker-compose up -d
```
3. **Check running containers:**
```bash
docker ps
```
4. **Open the app in your browser:**
[runs on localhost:5000](http://localhost:5000)

5. **Stop containers:**
```bash
docker-compose down
```

## Benefits:
   
-Easy setup: No need to install Python or dependencies manually.

-Consistency: Same behavior across all environments (dev, staging, production).

-Portability: Can run anywhere Docker is available.

-Isolation: Dependencies are separated from the host machine.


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

# wb8
Containerise a Flask application using Docker

app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
    return "<h1>Flask app running in Docker!</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)


    Dockerfile
    FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]


Build & run

docker build -t flask-container .
docker run -d -p 5000:5000 --name myflask flask-container
docker ps
# Visit http://localhost:5000



Here is your **exam-ready answer** in a clear format:

---

# **AIM**

To containerise a Flask web application using Docker and run it as a Docker container.

---

# **PROCEDURE**

## **Step 1: Create Flask Application (app.py)**

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
    return "<h1>Flask app running in Docker!</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### 🔹 Explanation (line by line)

* `from flask import Flask` → Imports Flask framework
* `app = Flask(__name__)` → Creates Flask application object
* `@app.route('/')` → Defines home route
* `def index()` → Function for home page
* `return "<h1>...</h1>"` → Displays message in browser
* `app.run(host='0.0.0.0', port=5000)` → Runs app and makes it accessible outside container

---

## **Step 2: Create requirements.txt**

```
flask
```

### 🔹 Explanation

* Lists Python dependencies required to run the app
* Here only Flask is needed

---

## **Step 3: Create Dockerfile**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### 🔹 Explanation (line by line)

* `FROM python:3.11-slim` → Lightweight Python base image
* `WORKDIR /app` → Sets working directory inside container
* `COPY requirements.txt .` → Copies dependency file
* `RUN pip install ...` → Installs Flask inside container
* `COPY . .` → Copies all project files into container
* `EXPOSE 5000` → Opens port 5000 for Flask app
* `CMD ["python", "app.py"]` → Runs Flask application

---

## **Step 4: Build Docker Image**

```bash
docker build -t flask-container .
```

### 🔹 Explanation

* `docker build` → Builds image
* `-t flask-container` → Names the image
* `.` → Current directory (Dockerfile location)

---

## **Step 5: Run Docker Container**

```bash
docker run -d -p 5000:5000 --name myflask flask-container
```

### 🔹 Explanation

* `docker run` → Starts container
* `-d` → Runs in background (detached mode)
* `-p 5000:5000` → Maps host port 5000 to container port 5000
* `--name myflask` → Names the container
* `flask-container` → Image name

---

## **Step 6: Check Running Container**

```bash
docker ps
```

### 🔹 Explanation

* Shows all running containers

---

## **Step 7: Access Application**

Open browser and go to:

```
http://localhost:5000
```

---

# **RESULT**

The Flask application was successfully containerised using Docker. The Docker container was built and run successfully, and the Flask web app was accessed in the browser at **[http://localhost:5000](http://localhost:5000)**, displaying the message:

```
Flask app running in Docker!
```

---

If you want, I can also give you a **very short 5-mark version or viva questions for this experiment**.


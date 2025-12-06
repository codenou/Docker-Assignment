# Dockerizing-a-Python-Flask-Application1
 this will the docker assignment

Problem Statement

Developers often face challenges in setting up consistent environments across different machines. A Python Flask application might work on one system but fail on another due to dependency issues, version mismatches, or missing configurations. Traditional deployment methods require manual intervention, leading to inefficiencies in scaling applications.

1️⃣ Install Required Tools
Check installation:
docker --version
python3 --version
git --version

2️⃣ Create Project Directory
Create your own folder

mkdir docker-flask-demo
cd docker-flask-demo


3️⃣ Create Flask Application (app.py)

from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Hello, Welcome to Dockerized Flask Application!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)


4️⃣ Create requirements.txt
Flask==2.2.5

5️⃣ Create Dockerfile
# Use official Python image
FROM python:3.10

# Set working directory inside container
WORKDIR /app

# Copy all files to container
COPY . /app

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose Flask app port
EXPOSE 5000

# Run the application
CMD ["python3", "app.py"]


6️⃣ Build the Docker Image

Run this inside your project folder:
docker build -t flask-app .

7️⃣ Run Docker Container
docker run -d -p 5000:5000 flask-app

8️⃣ Test the Application

Open your browser:

👉 http://localhost:5000

"C:\Users\dell\OneDrive\圖片\Screenshots\Screenshot 2025-11-16 000024.png"

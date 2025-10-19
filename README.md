# Project-Simple-Python-Web-App-in-Docker
Create a minimal Flask web app (Python) and run it inside a Docker container.

## docker-flask-app/
│
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
##  Python app


from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Dockerized Flask App!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
## Dockerfile

# Use official Python image
FROM python:3.10-slim

# Set working directory inside container
WORKDIR /app

# Copy files
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Expose port
EXPOSE 5000

# Run the app
CMD ["python", "app.py"]
## In your terminal:

docker build -t docker-flask-app .
docker run -p 5000:5000 docker-flask-app


Then open:
👉 http://localhost:5000

You’ll see:

Hello from Dockerized Flask App!
# What I Learned

Writing a Dockerfile

Building and running containers

Exposing Flask apps with Docker

# Docker Dashboard UI

A modern and responsive DevOps Dashboard UI built using HTML, CSS, Docker and Nginx.

## Features

- Modern DevOps Dashboard
- Responsive Design
- Sidebar Navigation
- Docker Statistics Cards
- Active Containers Table
- Recent Activity Section
- Dockerized using Nginx
- Professional Dark Theme UI

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx

## Project Structure

docker-dashboard/
├── index.html
├── style.css
├── script.js
├── Dockerfile
└── README.md

## Docker Commands

### Build Image

docker build -t docker-dashboard .

### Run Container

docker run -d -p 9000:80 --name dashboard docker-dashboard

### Stop Container

docker stop dashboard

### Remove Container

docker rm dashboard

## Dashboard Modules

- Dashboard Overview
- Running Containers
- Docker Images
- Volumes
- Networks
- CPU Usage
- Memory Usage
- Recent Activity

## Future Improvements

- Real-Time Monitoring
- Docker API Integration
- Charts and Analytics
- User Authentication
- Kubernetes Dashboard Integration

## Author

Salim Khan

Aspiring DevOps Engineer passionate about Linux, Docker, GitHub, AWS and Cloud Technologies.

## Project Goal

This project was created to improve Docker, GitHub and frontend development skills while building a professional DevOps portfolio.
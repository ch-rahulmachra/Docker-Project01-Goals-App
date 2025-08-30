## 🥅 Goals App
Multi-Container, Multi-Stage Deployment

## 📖 Description
The Goals App is a full-stack project where users can add, view, and delete personal goals. Goals are stored in MongoDB Atlas (production) or a local MongoDB container with volumes (development), ensuring data persists even if containers are deleted or restarted.

This project demonstrates a complete DevOps workflow: building multi-stage Docker images, using Docker Compose for orchestration, publishing images to Docker Hub, and deploying the application to AWS ECS with load balancing and task definitions.

The app is designed with security and scalability in mind:
	•	MongoDB Atlas with restricted user permissions (read/write only).
	•	Environment variables for dynamic configuration.
	•	Networking, bind mounts, and volumes for containerized development and production setups.

⸻

## 🚀 Features
	•	Add new goals 📝
	•	View existing goals 👀
	•	Delete goals with a click ❌
	•	Data persists across restarts (thanks to MongoDB Atlas / Docker volumes)
	•	Separate frontend and backend containers, deployed as a multi-container app
	•	Load balanced deployment on AWS ECS

⸻

## 🛠️ Skills & Tools Used
This project combines almost everything I’ve learned in the DevOps journey:
**Docker**
	•	Multi-container architecture
	•	Multi-stage builds
	•	Dockerfiles & Docker Compose
	•	Bind mounts & named volumes
	•	Docker commands for build, run, logs, networking
**Docker Hub**
	•	Publishing custom images
	•	Versioned tags & repo management
**Environment Variables**
	•	Dynamic configuration for backend/frontend
	•	Secure database credentials
**Networking**
	•	Service discovery in Docker Compose
	•	AWS ECS networking with load balancers
**AWS ECS**
	•	Clusters
	•	Task definitions
	•	Services & tasks
	•	Load balancers & target groups
**MongoDB Atlas**
	•	Managed database for production
	•	Network access control
	•	User with restricted read/write permissions
**Security**
	•	Role-based DB access
	•	Secure credentials via env vars
**Project Structure**
    ├── backend/
        ├── Dockerfile
    ├── env/
    ├── frontend/
        ├── Dockerfile
        ├── Dockerfile.prod
    ├── ScreenShots/
    ├── usedCommands.txt
    ├── docker-compose.yml
    ├── .gitignore
    └── README.md

⸻

## 🌐 Architecture
Development
	•	Backend uses MongoDB container with named volume
	•	Frontend + backend run via Docker Compose
	•	Env vars keep configs dynamic

Production (AWS ECS)
	•	Frontend + backend images pushed to Docker Hub
	•	ECS task definitions (one for frontend, one for backend)
	•	Services connected to separate load balancers
	•	Backend connected to MongoDB Atlas

⸻

## 🎯 How it works
	1.	User visits the frontend load balancer DNS.
	2.	React app calls the backend load balancer DNS.
	3.	Backend API handles requests and interacts with MongoDB Atlas.
	4.	Goals are stored/retrieved/deleted persistently.

⸻

## 📸 Screenshots
Screenshots are available in the /ScreenShots folder.
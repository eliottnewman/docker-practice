#Docker Nginx & Python(Flask) & Docker Compose

#Poject Overview

An introductory project for learning Docker image building, container operation, and multi-container orchestration with Docker Compose.
This project demonstrates a common production architecture:
Browser -> Nginx -> Python Web Service

#Environment

-OS:Win11
-Virtualiztion:Docker,Docker Compose

##Objectives

-Dockerfile builds an image
-Operation principle of Docker containers
-Docker port mapping
-Docker volume mounting
-Docker Compose Multi-container Management
-Nginx reverse proxy
-Network communication between containers

---

##Step Perfoemed

###1.Stat Project
cd dockers
docker compose up -build
docker compose up -d --build

###2.Check operating status
docker ps
docker compose logs
docker compose logs web

###3.Access Test
http://localhost

###4.Stop Project
docker dompose down

Spring Boot Blog REST API

This is a simple Blog Post REST API project built using Spring Boot, Spring Security with JWT, JPA/Hibernate, and MySQL. It provides a secure backend with authentication, user management, and CRUD operations for posts, comments, albums, photos, and todos.

Features

JWT authentication and role-based access (user and admin)

CRUD operations for posts, comments, albums, photos, and todos

User registration, login, and profile management

MySQL database integration

Clean and layered project structure

Technologies Used

Spring Boot

Spring Security and JWT

Spring Data JPA and Hibernate

MySQL

Maven

Setup Instructions

Clone the repository

git clone https://github.com/coma123/Spring-Boot-Blog-REST-API.git
cd Spring-Boot-Blog-REST-API


Create a MySQL database

CREATE DATABASE blogapi;


Run the script in src/main/resources/blogapi.sql.

Update MySQL username and password in src/main/resources/application.properties.

Run the application

mvn spring-boot:run


The application will start at http://localhost:8080

API Endpoints

Auth: /api/auth/signup, /api/auth/signin

Users: /api/users/me, /api/users/{username}

Posts: /api/posts, /api/posts/{id}

Comments: /api/posts/{postId}/comments

Albums: /api/albums, /api/albums/{id}/photos

Photos: /api/photos, /api/photos/{id}

Todos: /api/todos, /api/todos/{id}/complete

Description

This project is designed as a backend for a blog application. It allows users to register, log in, create posts, comment on posts, manage albums and photos, and maintain personal todo lists. Admin users have additional privileges to manage other users and content. The API follows RESTful principles and can be integrated with any frontend framework.

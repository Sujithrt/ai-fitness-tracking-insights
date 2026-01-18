# AI Fitness Tracking & Insights

AI Fitness Tracking & Insights is a secure, microservices-based fitness platform that provides personalized workout routines, nutrition recommendations, and progress tracking using AI-driven insights.

The system is designed with a cloud-native microservices architecture, emphasizing scalability, security, and intelligent personalization.

## Features

- Personalized workout recommendations based on user goals and activity history  
- AI-generated nutrition suggestions using OpenAI  
- Fitness progress tracking and analytics  
- Secure authentication with role-based access control  
- Microservices architecture for scalability and independent service evolution  

## Architecture Overview

The platform follows a Spring Boot microservices architecture with centralized routing and authentication:

- Independent backend services for users, workouts, nutrition, and progress  
- API Gateway for request routing and load balancing  
- OAuth2/JWT-based security using Keycloak  
- AI-powered recommendation engine for workouts and meals  


## Microservices

- **User Service**  
  Handles user registration, authentication, and role management.

- **Workout Service**  
  Manages workout plans and exercise routines.

- **Nutrition Service**  
  Integrates with OpenAI to generate personalized meal recommendations.

- **Progress Service**  
  Tracks workout completion, nutrition adherence, and fitness progress.

- **Gateway Service**  
  Acts as a centralized entry point for routing and security enforcement.


## Security

- Authentication and authorization managed via Keycloak  
- OAuth2 and JWT-based access control  
- Role-based authorization for protected APIs  
- Secure token validation across services  


## AI Integration

The platform leverages OpenAI APIs to generate:
- Personalized workout plans  
- Nutrition recommendations tailored to user preferences and goals  

AI recommendations are dynamically generated based on user profile data and activity history.


## Tech Stack

### Backend
- Spring Boot (Microservices and REST APIs)  
- Spring Cloud (Service Discovery, API Gateway)  
- Keycloak (OAuth2 and JWT-based authentication)  
- OpenAI API (AI-powered recommendations)  

### Frontend
- React.js (Interactive and responsive user interface)  


## Getting Started

### Prerequisites
- Java 17 or higher  
- Node.js 18 or higher  
- Docker  
- Keycloak instance  
- OpenAI API key  

![image](https://github.com/user-attachments/assets/2967c02f-76b9-4311-b325-cf429cf845fb)
http://localhost:8080/swagger-ui/index.html

Built by Eduardo Machado

---

## Example requests:
User registration:
`curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"password123"}' `
  //Output: User registered successfully!

User login returning the JWT token
  `curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"password123"}'`
  //Output: JWT TOKEN

# Project Goal
The main goal of this small project was to consolidate my learning on JWT, Swagger, and RabbitMQ. So I built a project with a User entity that can send messages — when the user logs in, they receive a JWT token, which is required to send a message, and so on.

## Spring Initializr link (I know it's not necessary, but it's here for future projects)
https://start.spring.io/#!type=maven-project&language=java&platformVersion=3.4.4&packaging=jar&jvmVersion=21&groupId=com.jowdev&artifactId=simpleapi&name=simpleapi&description=Demo%20project%20for%20Spring%20Boot&packageName=com.jowdev.simpleapi&dependencies=data-jpa,h2,amqp,security,web

# Spring Boot API Operation Flow
## Here is a numbered step-by-step explanation of how the API works at runtime:

### Authentication Flow

The user sends a registration request to /api/auth/register with username and password
The AuthController receives the request and forwards it to the AuthService
The AuthService checks whether the username already exists in the database via the UserRepository
If it doesn't exist, the AuthService encrypts the password using the PasswordEncoder
The new user is saved to the database with the encrypted password
The AuthController returns a success response to the client
The user sends a login request to /api/auth/login with username and password
The AuthController forwards it to the AuthService
The AuthService uses the AuthenticationManager to authenticate the user
If the credentials are correct, the JwtService generates a JWT token
The JWT token is returned to the client in the response

### Authenticated Request Flow

The client sends a request to a protected endpoint (e.g. /api/messages) including the JWT token in the Authorization: Bearer [token] header
The JwtAuthFilter intercepts the request before it reaches the controller
The filter extracts the token from the request header
The JwtService validates the token and extracts the username
The UserDetailsService loads the user details via the username
The JwtService checks whether the token is valid for that user
If valid, it creates an Authentication object and sets it in the SecurityContext
The request continues its normal flow to the appropriate controller

### Message Creation Flow

The authenticated user sends a POST request to /api/messages with the message content
The MessageController receives the request and forwards it to the MessageService
The MessageService extracts the authenticated user from the SecurityContext
A new Message instance is created with the content, timestamp, and user
The message is saved to the database via the MessageRepository
The message is sent to RabbitMQ via the RabbitMQService
The RabbitMQService uses the RabbitTemplate to send the message to the configured exchange
The exchange routes the message to the corresponding queue
The MessageController returns the created message to the client

### Asynchronous Processing Flow

The method annotated with @RabbitListener in the MessageService listens to the message queue
When a new message arrives in the queue, the listener is triggered
The listener processes the message (in this example, it just logs it to the console)
Processing happens asynchronously, independent of the original HTTP request

### Message Query Flow

The authenticated user sends a GET request to /api/messages
The MessageController receives the request and forwards it to the MessageService
The MessageService uses the MessageRepository to fetch all messages
The messages are returned to the client in the response

### Swagger Documentation Flow

The user accesses the /swagger-ui.html URL in the browser
The OpenApiConfig provides the API's configuration and metadata
Swagger UI is rendered based on the controllers' annotations
The user can view and test the endpoints directly through the interface

This flow illustrates how the different parts of the application interact with each other, from authentication to asynchronous message processing via RabbitMQ.
# spring-rabbitmq
# spring-jwt-rabbitmq
# spring-jwt-rabbitmq

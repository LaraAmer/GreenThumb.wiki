# Objective:
We aim to build a backend API for "GreenThumb", a platform designed to promote
urban gardening, sustainable living, and community-driven food production. Our API will support features like Community Gardens , Crop Planning and Tracking, Knowledge Sharing, Resource Exchange,  Volunteer Coordination, and Local Partnership Integration .Integration with external APIs will enhance data accuracy, while mandatory features include CRUD operations, comprehensive API documentation, user privacy measures, roles management, and error handling/logging functionalities.  Our goal is to enhance the process of planting and growing crops in the best possible way within a cooperative framework between partners.

# Key Features:
## Core Features
### 1) Community Gardens:
 A list of community gardens that allows people to locate and get involved in local gardening activities. Includes information on the gardens' locations, available plots, and particular growing conditions .

### 2) Crop Planning and Tracking:
 To help with data-driven decision-making and resource efficiency, users can plan and track their gardening activities, such as crop rotations, planting schedules, and harvest records.

### 3) Knowledge Sharing:
 An organized collection of gardening instructions, procedures, and best practices submitted by organizations and expert gardeners that promotes community information exchange.

### 4) Resource Exchange:
 a website where users can trade or share gardening supplies, including equipment, seeds etc.

### 5) Volunteer Coordination:
 arranging volunteers for events, workshops, and community garden upkeep; encouraging community cooperation.

### 6) Local Partnership Integration:
 integration to market their products, services, and events with nearby farmers, nurseries, and organizations.

## Additional Features
### 1) Sign Up:
A new user is added, when you enter its information and set login=0 as the starting value, and we ask the user to log in
### 2) Login:
 Upon successful authentication, the login function generates a JWT token, updates the user's token and login status in the database, and handles user login by verifying the user's credentials against the stored password hash.
### 3) logout:
 The logout function invalidates the user's session token stored in the database upon logout, ensuring secure session management.

# Technical Specifics
## Framework: Nodejs
The application is built using Node.js as its runtime environment, providing a solid and scalable framework for server-side software development. Furthermore, a number of libraries improve the codebase's effectiveness and functionality:
### Express:
a Node.js web application framework that makes it easier to create scalable and reliable APIs.
### Nodemon:
An application that streamlines the development process by automatically restarting the server and keeping an eye out for changes in the codebase.
### request:
Simplifies HTTP request handling in Node.js applications, providing a more user-friendly interface compared to Node's built-in http module.
### bcryptjs:
 Facilitates secure password hashing, enhancing user data protection within the application.
### body-parser:
allows data extraction from HTTP requests to be made easier by parsing incoming request bodies in a middleware.
### dotenv:
controls environment variables using a '.env' file, guaranteeing that private configuration information is kept safe and apart from code.
### cors:
Middleware for enabling Cross-Origin Resource Sharing (CORS) in Node.js applications, allowing secure communication between different domains.
###  jsonwebtoken:
Facilitates the generation and verification of JSON Web Tokens (JWT), enabling stateless authentication mechanisms.

# Database: MYSQL
The popular relational database system MySQL is used by the program to maintain its data. With its organized method of storing and retrieving data via tables and SQL queries, MySQL delivers scalability and dependability for data storage requirements.
# REST API
Representational State Transfer (REST) principles guide the architecture of the application's APIs. RESTful APIs provide a standardized means of communication across different software systems. This architecture emphasizes stateless client-server communication, which enhances maintainability and scalability.
# External API Integration
The application integrates the weather API To track weather conditions and know the appropriate climate for growing a particular crop.
# Version Control: Git
The project's version control system is called Git. It facilitates efficient tracking of modifications made to the source code over time, hence optimizing developer collaboration.
# Github
GitHub serves as the collaboration platform for the development team. It leverages the Git version control system and provides additional features such as issue tracking, project management, and pull requests. GitHub enhances team coordination, allowing developers to work collaboratively, review code changes, and manage the project's lifecycle effectively.
# Postman
a popular tool used for developing, testing, and managing APIs. It provides a user-friendly interface to make HTTP requests, inspect responses, and organize API requests into collections for easy reuse and sharing.

https://greenthumb-8133.postman.co/workspace/greenthumb-Workspace~af40ef45-f486-4e77-a62d-8b745c91609a/collection/35577548-b1d5bf3d-4fe4-48f9-833a-015548e10778?action=share&creator=35577548

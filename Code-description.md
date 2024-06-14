## 1. config folder
**- dbconnection.js**

In this folder we have dbconnection.js file (MySQL Connection Module) : This code is for connecting to a MySQL database using MySQL library, The module exports a function (connectToDB) that we called to initiate the connection, and it provides feedback on the success or failure of the connection attempt through console logs.

## 2. middleware folder

The project's protected routes' JSON Web Token (JWT) authentication is managed by the authenticateToken.js file. It defines a middleware function called authenticateJWT, which checks the request header for the existence and legitimacy of a JWT. The proper HTTP responses (401 for unauthorized and 403 for forbidden) are returned if the token is missing or invalid. After verification is successful, it queries the database to make sure the token belongs to a user in the users table. This gives access to the decoded data of the verified user, which is kept in req.user. This middleware, which validates tokens using a predefined secret key (JWT_SECRET_KEY), is essential for managing user sessions and safeguarding endpoints.

## 3. controllers
**-login.js**

All user authentication functions, including login and logout, are managed by the login.js file. In order to validate user credentials for login, it searches the database for a hash of the username and password that match. If successful, the user's login status is updated, a JWT token is generated, and the token is returned. When a user logs out, the JWT token is deleted and their login status is changed to logged out. The file guarantees the safe management of authentication procedures and responds to errors by providing the client with pertinent information.

**-signup.js**

User registration is handled by the signup.js file. It defines a signUp function that creates a verification token, pulls user data from the request, and adds it to the users table in the database. The user is prompted to log in upon success. In the event of an error, a response is returned stating that the email, username, or user ID may already be in use. The signUp feature is exported so that it can be utilized in other areas of the program.

**-crops.js**

The Crops.js file contains functions for managing crop data in a database. These functions include the ability to display all crops, add new crops, update existing crops, and delete crops according to various parameters like crop ID, user ID, or garden ID. The file contains user permission checks, limiting add, update, and delete capabilities to only those users who hold the "owner" role. Additionally, it has tools for searching crops by crop ID or user ID. Potential errors are handled by sending relevant messages that update the status of the operation.

**-garden.js**

Plot and garden operations are managed by the garden.js file. It has features to search for gardens and plots based on particular parameters, add, remove, and update gardens and plots, as well as display all gardens and plots. Based on the outcomes of these operations, the functions communicate with the database and send suitable HTTP responses.

**-knowledgebase.js**

The knowledge base's operations are controlled by the knowledgebase.js file. It has the ability to search entries by author ID or title, display all entries, add new entries, delete entries by guide ID or author ID, and update entries by guide ID. The "owner" role is the only one that can carry out these tasks. Based on the results of the operations, the functions communicate with the database and send the proper HTTP responses.

**-localpartners.js**

Within the project, local partner operations are managed by the localpartners.js file. It has features to search partners by ID or contact email, display all local partners, add new partners, delete partners by ID or name, update partner details by ID, and delete partners. Only users who have been assigned the "owner" role are able to access these operations. To carry out CRUD (Create, Read, Update, Delete) operations and handle errors with suitable HTTP responses, the functions communicate with the database.

**-Resources.js**

Project-related resource operations are managed by the Resources.js file. It has the ability to search for resources by ID or availability, retrieve all resources, add new resources, delete resources by ID or availability status, update resource details by ID, and let users "buy" resources by lowering their quantity and changing the availability status. Only users who have been assigned the "owner" role are able to access these operations. In order to maintain data integrity and user experience, the file performs CRUD (Create, Read, Update, Delete) operations using database queries and guarantees error handling with suitable HTTP responses.

**-volunteer_work.js**

The project's volunteer work operations are managed by the volunteer_work.js file. It offers the ability to search for volunteer work entries by volunteer ID or volunteer work name, retrieve all volunteer work entries from the database, add new volunteer work entries, delete entries by volunteer work ID, and update volunteer work details. Only users who have been assigned the "owner" role are able to access these operations. In order to maintain data integrity and user experience, the file performs CRUD (Create, Read, Update, Delete) operations using database queries and guarantees error handling with suitable HTTP responses.

## 4. routes

In order to manage various functionalities related to users, knowledge base, crops, local partners, sign up, login, resources, volunteer work, and garden operations, the userRoute.js file defines multiple API routes using Express.js. To guarantee authorized access, every route is secured with JWT authentication through the use of the authenticateJWT middleware. Through controller functions imported from../controllers/, it includes operations like retrieving, deleting, adding, updating, and searching data in corresponding database tables. For the purpose of managing user interactions and data management within the project, this file acts as a central routing mechanism for HTTP requests.

* /showallknowledgebase: Endpoint for fetching all knowledge base entries.
* /search_knowledgebase_by_author/:id: Endpoint for searching knowledge base entries by author ID.
* /search_knowledgebase_by_title/:title: Endpoint for searching knowledge base entries by title.

* /delete_knowledgebase_by_guide_id/:id: Endpoint for deleting knowledge base entries by guide ID.

* /delete_knowledgebase_by_author_id/:id: Endpoint for deleting knowledge base entries by author ID.

* /add_knowledgebase: Endpoint for adding a new knowledge base entry.

* /update_knowledgebase_by_guide_id/:id: Endpoint for updating knowledge base entries by guide ID.

* /showallcrops: Endpoint for fetching all crop records.

* /deleteIDcrop/:id: Endpoint for deleting crops by crop ID.

* /deleteCropByUserId/:id: Endpoint for deleting crops by user ID.

* /deleteCropBygardenId/:id: Endpoint for deleting crops by garden ID.

* /addcrop: Endpoint for adding a new crop record.

* /updateCrop/:id: Endpoint for updating crop records by crop ID.

* /searchcropByIdCrop/:id: Endpoint for searching crops by crop ID.

* /searchcropByIdUser/:id: Endpoint for searching crops by user ID.

* /showalllocalpartners: Endpoint for fetching all local partners.

* /deleteBypartner_id/:id: Endpoint for deleting local partners by partner ID.

* /deleteBypartner_name/:id: Endpoint for deleting local partners by partner name.

* /addlocalpartners: Endpoint for adding a new local partner.

* /updatelocalpartners/:id: Endpoint for updating local partners by partner ID.

* /searchlocalByEmail/:contact_email: Endpoint for searching local partners by contact email.

* /searchlocalpartnersByIdpartner/:id: Endpoint for searching local partners by partner ID.

* /signUp: Endpoint for user sign up.

* /login: Endpoint for user login.

* /logout: Endpoint for user logout.

* /showallresources: Endpoint for fetching all resources.

* /deleteIDresources/:id: Endpoint for deleting resources by resource ID.

* /addresources: Endpoint for adding a new resource.

* /updateresources/:id: Endpoint for updating resources by resource ID.

* /searchResourcesByIdResources/:id: Endpoint for searching resources by resource ID.

* /searchAvailableResources: Endpoint for searching available resources.

* /deletenotavailableresources: Endpoint for deleting not available resources.

* /buyResourceById/:id: Endpoint for buying a resource by resource ID.

* /showallvolunteer: Endpoint for fetching all volunteer work records.

* /deleteIDvolunteer/:id: Endpoint for deleting volunteer work by volunteer ID.

* /addvolunteer: Endpoint for adding a new volunteer work record.

* /searchvolunteerById/:id: Endpoint for searching volunteer work by volunteer ID.

* /updatevolunteer/:id: Endpoint for updating volunteer work by volunteer ID.

* /showallgarden: Endpoint for fetching all garden records.

* /deleteIDgarden/:id: Endpoint for deleting gardens by garden ID.

* /addGarden: Endpoint for adding a new garden.

* /updateGarden/:id: Endpoint for updating gardens by garden ID.

* /searchGardenById/:id: Endpoint for searching gardens by garden ID.

* /searchgardenByname/:name: Endpoint for searching gardens by garden name.

* /searchgardenBylocation/:location: Endpoint for searching gardens by location.

* /showallPlots: Endpoint for fetching all plots records.

* /deleteIDplots/:id: Endpoint for deleting plots by plot ID.

* /addPlots: Endpoint for adding a new plot.

* /updatePlots/:id: Endpoint for updating plots by plot ID.

* /searchPoltById/:id: Endpoint for searching plots by plot ID.

## 5. .env

The .env file stores sensitive configuration settings and API keys for the project. It includes database credentials (**DATABASE**, **DATABASE_HOST**, **DATABASE_USER**, **DATABASE_PASSWORD**), SMTP email settings (**SMTP_MAIL**, **SMTP_PASSWORD**), and API keys for various services such as OpenAI (**OPENAI_API_SECRET**), OpenWeatherMap (**OPENWEATHERMAP_API_KEY**), and Plant.id (**PLANT_ID_API_KEY**). Additionally, it defines the JWT secret (**JWT_SECRET**) used for authentication. This file is crucial for securely managing sensitive information and should not be shared publicly or checked into version control systems.

## 6.index.js

The index.js file serves as the entry point for the project. It initializes an Express.js server that handles API routes and middleware configurations. Key functionalities include parsing JSON bodies, enabling CORS support, and setting up routes for user management (userRoute). Error handling middleware is also implemented to manage and respond to errors uniformly across the application. Additionally, the file integrates external API calls for weather data retrieval (/weather/:city) and plant identification (/plant-id), utilizing environment variables (OPENWEATHERMAP_API_KEY and PLANT_ID_API_KEY) for API authentication. This file orchestrates the server startup on a specified port (PORT) and ensures proper logging of server status and errors.

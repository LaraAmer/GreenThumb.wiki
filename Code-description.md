## 1. config folder
**- dbconnection.js**

In this folder we have dbconnection.js file (MySQL Connection Module) : This code is for connecting to a MySQL database using MySQL library, The module exports a function (connectToDB) that we called to initiate the connection, and it provides feedback on the success or failure of the connection attempt through console logs.
## 2. controllers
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

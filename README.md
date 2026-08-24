# Executive Summary
Travlr Getaways requires a web-based application to assist users in travel planning.

To assist Travlr Getaways in creating a fully functioning web-based application, we will be using the MEAN stack in forming the application’s architecture. The application will include a database, web framework, front-end framework, and a web server. This will be achieved by using MongoDB for the database, Express for the web framework, Angular for the front-end framework, and Node.js for the web server. The whole framework will be written in JavaScript, given that all supporting technologies listed can support this language. By using Angular for the front-end framework, we will be able to provide single-page application functionality to our users, both customers and administrators, for fast page loading times.

For the customer-facing side, there are three main components: Express for the web framework, Handlebars as a templating engine, and MongoDB as the database. Express will handle the static content of the webpage, while Handlebars will use its templating engine to generate templates and populate them with content. MongoDB will provide Handlebars with any needed information in this process.

For the administrator SPA, we will be using Angular. Angular, unlike Express, is a single-page application (SPA), so it will allow administrators to manage data within the website in a more dynamic and efficient way. Angular will work with MongoDB to update and make changes to the database whenever administrators make changes to the website.

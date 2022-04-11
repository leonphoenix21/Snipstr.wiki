# Snipster
This web app is a clone of Flickr.
It is a place for people to share their personal images with everyone

## Index
    * [MVP FEATURE LIST](https://github.com/leonphoenix21/Snipstr/wiki/Feature-List)
    * [DATABASE SCHEMA](https://github.com/leonphoenix21/Snipstr/wiki/DB-SCHEMA)
    
## Technologies Used
* HTML, CSS, Javascript, React, Redux, Express, PostgreSQL, VS Code, and Github

## How to Use
1. Clone this reopository
2. Run npm install from the root directory
3. In PSQL, run CREATE USER <name> WITH PASSWORD '<password>' CREATEDB (replacing the name with a username, and password with a password)
4. Create a new .env file based on the .env.example file in the backend directory
5. Enter your username, password, and desired database name into the .env as well as a JWT_SECRET and your desired port (preferably 500);
6. Add "proxy": "http://localhost:<PORT> to your package.json within the frontend directory, matching the port with the port specified in your .env file.
7. Run the following commands in order...
    * npx dotenv sequelize db:create
    * npx dotenv sequelize db:migrate
    * npx dotenv sequelize db:seed:all
8. Start the services in the backend with npm start
9. Start the services in the frontend with npm start
10. You may use the Demo Login or Create an Account to begin using the site.
    * POST /api/lists/:id
    * PATCH /api/lists/:id
    * DELETE /api/lists/:id
## Index
    * Create, View, Edit and Delete picture
    * Create, View, Edit and Delete albums
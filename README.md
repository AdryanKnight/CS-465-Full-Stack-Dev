# Travlr Getaways - CS 465 Full Stack Application

This repository contains the Travlr Getaways customer-facing Express/Handlebars site, REST API, MongoDB/Mongoose data layer, and Angular administration SPA.

## Module Seven security update

The administration workflow now uses token-based authentication. The API includes user registration and login endpoints, passwords are stored as salted PBKDF2 hashes, and successful authentication returns an HMAC-SHA256 JSON Web Token. Trip read endpoints remain available for the public site, while add, update, and delete endpoints require a valid Bearer token. The Angular admin SPA includes an administrator login form, authentication route guard, logout control, local token storage, and an HTTP interceptor that attaches the token to secured API requests.

## Run the Express API/customer site

1. Run `npm install` in the project root.
2. Start MongoDB locally.
3. Run `npm run seed` if the trip database needs to be populated.
4. Run `npm start`.

## Run the Angular administration SPA

1. Open a second terminal in `app_admin`.
2. Run `npm install`.
3. Run `npm start`.
4. Open the Angular development URL shown in the terminal and use `/login`.

See `MODULE7_TESTING.txt` for the Postman authentication and CRUD verification sequence.

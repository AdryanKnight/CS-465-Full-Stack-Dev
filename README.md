# CS-465-Full-Stack-Dev
## Module 5 REST API

The application now separates database/API concerns into `app_api`. The Express API exposes `GET /api/trips` for the full trip collection and `GET /api/trips/:tripCode` for one trip. The server-rendered `/travel` page retrieves its data through the API instead of reading the JSON seed file directly.

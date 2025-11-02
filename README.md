# Products CRUD App (with Authentication)

This is a ready-to-run Node.js + Express + MongoDB project implementing:
- User registration and login (bcrypt + express-session)
- CRUD operations for **Products**
- Search by product name (with MongoDB index)
- EJS templates for views

## Quick start

1. Copy `.env.example` to `.env` and set values.
2. `npm install`
3. Start MongoDB (e.g., `mongod`) or use Atlas and set `MONGO_URI`.
4. `npm run dev` (requires nodemon) or `npm start`.
5. Open `http://localhost:3000`.

## Notes

- The `Product` model has an index on `name`. To ensure the index exists run in `mongosh`:
```
use products_crud_auth
db.products.createIndex({ name: 1 })
```
- To check whether a query uses the index:
```
db.products.find({ name: "Some Name" }).explain("executionStats")
```

# BlogCraft - API Planning

## 1. Introduction
API (Application Programming Interface) allows the React frontend to communicate with the Node.js and Express backend.

BlogCraft uses REST APIs to manage users, blog posts and tags.

## 2. Authentication APIs

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Login an existing user |
| POST | /api/auth/logout | Logout the user |

## 3. Blog Post APIs

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | /api/posts | View published posts |
| GET | /api/posts/:id | View a particular post |
| POST | /api/posts | Create a new post |
| PUT | /api/posts/:id | Update an existing post |
| DELETE | /api/posts/:id | Delete a post |
| PATCH | /api/posts/:id/publish | Publish a draft post |

## 4. Tag APIs

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | /api/tags | View all tags |
| POST | /api/tags | Create a new tag |
| PUT | /api/tags/:id | Update a tag |
| DELETE | /api/tags/:id | Delete a tag |

## 5. API Permissions

| Action | Permission |
|--------|------------|
| View published posts | Everyone |
| View draft posts | Post author only |
| Create posts | Logged-in users |
| Edit posts | Post author only |
| Delete posts | Post author only |
| Publish posts | Post author only |
| View tags | Everyone |
| Create tags | Logged-in users |
| Edit tags | Authorized users |

## 6. Important Rules
1. Only registered users can create blog posts.
2. Users can edit only their own posts.
3. Users can delete only their own posts.
4. Draft posts must not be visible to other users.
5. Published posts can be viewed by everyone.
6. Duplicate tags should not be created.
7. API requests must validate user input.
8. Protected APIs must check authentication.

## 7. Technology Used
- Frontend: React.js
- Backend: Node.js
- Framework: Express.js
- API Style: REST API
- Data Format: JSON

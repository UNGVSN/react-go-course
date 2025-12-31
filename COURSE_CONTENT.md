# Working with React and Go (Golang)

Complete course curriculum extracted from Udemy. Learn how to build a single page application in React, with data supplied by a Go back end REST API.

**Instructor:** Trevor Sawler
**Total Duration:** 13 hours
**Total Lectures:** 123
**Total Sections:** 13
**Skill Level:** Intermediate
**Last Updated:** June 2024

---

## Course Overview

Build amazing single page applications with React JS and connect them to a powerful Go backend API. This course covers React 18 with hooks, React Router v6, JWT authentication with refresh tokens, PostgreSQL integration, and GraphQL.

### What You'll Learn
- Build amazing single page applications with React JS
- Build reusable, composable components in React
- Build a REST API in Go that handles JSON requests, and serves JSON responses
- Build an API in Go that handles GraphQL requests

### Prerequisites
- A basic knowledge of the Go programming language
- A basic knowledge of Javascript
- A basic knowledge of HTML

---

## Section 1: Introduction
**Duration:** 4 lectures • 10min

Getting started with the course:
- Welcome
- A bit about me
- Asking for help
- Mistakes. We all make them.

---

## Section 2: Setting up our development environment
**Duration:** 4 lectures • 5min

Development environment setup:
- Installing Node
- Installing Go
- Installing Visual Studio Code
- Installing Docker

---

## Section 3: Getting Started with React
**Duration:** 16 lectures • 1hr 46min

React fundamentals and core concepts:
- How React works
- Hello world with React using Classes
- Hello world with React using functional components
- Styling Components
- Using Bootstrap CSS
- Using props: passing data to components
- React and State I
- React and State II
- React and State III
- React and State IV
- React and State V
- Intercepting form submissions with onSubmit()
- handleSubmit() continued
- Ref: using references in React
- References with components: forwardRef()
- Class Lifecycle

---

## Section 4: Getting started with our main project: Go Watch a Movie
**Duration:** 8 lectures • 52min

Building the main React application:
- Getting started with our project
- Setting up the application layout
- Getting started with React Router v6
- Configuring React Router
- Using React Router's Link
- Working on the Movies component
- Routing from the Movies component to individual movies
- Displaying an individual movie

---

## Section 5: Setting up User Login
**Duration:** 5 lectures • 34min

User authentication UI:
- Working on the Login button
- Creating the login form
- Giving the Login component access to setJWT
- Adding error messages and redirects to the Login component
- Logging out

---

## Section 6: Getting started with our Back End API
**Duration:** 9 lectures • 55min

Building the Go REST API:
- Starting the back end API
- Adding handlers and routes to our API
- Installing a routing package
- Adding a route to our handlers
- Returning JSON from our API
- Returning a list of movies as JSON
- Connecting the front end to the back end API
- Enabling CORS middleware
- Enabling React's proxy to the back end API

---

## Section 7: Connecting to Postgres
**Duration:** 6 lectures • 43min

Database integration with PostgreSQL:
- Setting up our database using Docker
- Getting started connecting our API to Postgres
- Installing a database driver and connecting to Postgres
- Setting up a database repository I
- Setting up a database repository II
- Improving the allMovies handler to use our database

---

## Section 8: Working with JSON
**Duration:** 4 lectures • 17min

JSON handling utilities:
- Setting up utils.go and a writeJSON helper function
- Adding a readJSON helper function
- Adding an errorJSON helper function
- Using our errorJSON helper function

---

## Section 9: Authentication with JWT
**Duration:** 19 lectures • 2hr 12min

JWT authentication implementation:
- Installing a JWT package
- Generating tokens
- Setting default values for JWT tokens
- Creating a handler to generate a JWT
- Trying out our handler
- Generate refresh token cookie
- Reading a JSON payload in the authenticate handler
- Looking up a user by email
- Validating a password
- Updating the Login component on the front end
- Refresh tokens I
- Refresh tokens II
- Refresh tokens III
- Refresh tokens IV
- Refresh tokens V
- Protecting routes using JWT tokens
- Authentication middleware
- Adding our middleware to routes
- Trying our our protected routes

---

## Section 10: Create/Read/Update/Delete for our Movie Catalogue
**Duration:** 29 lectures • 3hr 11min

Complete CRUD functionality:
- Starting on the Add/Edit movie component
- Creating a select component
- Creating a checkbox component
- Using our input controls to create the edit movie form
- Continuing to work on the EditMovie component
- Getting a movie and Genres from the database
- Creating handlers to get movies for public and admin
- Displaying a movie to the public on the front end
- Getting started with showing genres on the Add/Edit movie component
- Adding checkboxes for genres to the front end form
- Enabling checkbox clicks on the EditMovie component
- Validation I
- Validation II
- Creating a database method to insert a movie
- Creating a handler to insert a movie
- Getting a movie image from a remote API I
- Getting a movie image from a remote API II
- Handling genres when inserting a movie
- Inserting a movie from the front end
- Trying out adding a movie
- Editing an existing movie I
- Editing an existing movie II
- Editing an existing movie III
- Writing the handler to update a movie
- Trying out editing a movie from the front end
- Getting started with deleting a movie
- Deleting a movie II
- Deleting a movie III
- Deleting a movie IV

---

## Section 11: Displaying movies by Genre
**Duration:** 4 lectures • 27min

Genre-based filtering:
- Getting started with listing movies by Genre
- Creating a handler to list movies by Genre
- Modifying the front end to list movies by Genre
- Creating the OneGenre component

---

## Section 12: GraphQL
**Duration:** 6 lectures • 55min

GraphQL integration:
- Getting started with GraphQL
- GraphQL II
- GraphQL III
- Creating a handler for GraphQL
- Connecting to our GraphQL endpoint from the front end
- Adding search functionality

---

## Section 13: Deploying our application
**Duration:** 9 lectures • 46min

Production deployment:
- Configuring environment variables with .env
- Preparing the back end for deployment
- Dumping our database for the live server
- Copying files to the server for deployment
- Populating the database on the live server
- Starting our back end with Supervisor
- Configuring Caddy
- Trying out our live application
- Fixing the Genres component

---

## Technologies Covered

- **Frontend:** React 18, React Router v6
- **Backend:** Go (Golang)
- **Database:** PostgreSQL
- **Authentication:** JWT (JSON Web Tokens) with Refresh Tokens
- **API:** REST API, GraphQL
- **Containerization:** Docker
- **Deployment:** Supervisor, Caddy

---

## Key Features Built

1. **React SPA** - Single Page Application with React 18
2. **Go REST API** - Backend API serving JSON responses
3. **JWT Authentication** - Secure authentication with refresh tokens
4. **PostgreSQL Integration** - Database repository pattern
5. **Movie Catalogue CRUD** - Complete Create/Read/Update/Delete
6. **GraphQL Endpoint** - Alternative API query method
7. **Genre Filtering** - Browse movies by genre
8. **Production Deployment** - Full deployment with Caddy

---

## Projects Built

1. **Go Watch a Movie** - Full-stack movie catalogue application
   - React frontend with routing
   - Go backend REST API
   - PostgreSQL database
   - JWT authentication
   - GraphQL support
   - Production deployment

---

## Learning Path

### Part 1: Foundations (Sections 1-3)
- Course introduction
- Development environment setup
- React fundamentals

### Part 2: React Application (Sections 4-5)
- Main project setup
- React Router v6
- User login UI

### Part 3: Go Backend (Sections 6-8)
- REST API development
- PostgreSQL integration
- JSON handling

### Part 4: Authentication (Section 9)
- JWT implementation
- Refresh tokens
- Protected routes

### Part 5: CRUD Operations (Sections 10-11)
- Movie management
- Genre filtering

### Part 6: Advanced & Deployment (Sections 12-13)
- GraphQL integration
- Production deployment

---

## Resources

- [React Documentation](https://react.dev/)
- [React Router Documentation](https://reactrouter.com/)
- [Go Documentation](https://go.dev/doc/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [JWT.io](https://jwt.io/)
- [GraphQL Documentation](https://graphql.org/learn/)

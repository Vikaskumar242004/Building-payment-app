
## Build a basic version of PayTM


we are building a PayTM like application that let's users send money to each other given an initial dummy balance 


# Step 2 User Mongoose Schemas

  we need to support 3 routes for user authentication 

   1. allow user to sign in 
   2. allow user to sign up
   3. allow user to update their information (firstname, lastname, password) 
   

   to start off, create the mongo schema for the users table

   1. create a new file (db.js) inn the root folder
   2. import mongoose and connect to a database of your choice
   3. create the mongoose schema for the users table
   4. export the mongoose model from the file (call it user)


# Step 3 

in the index.js file, route all the requests to /api/v1 to apiRouter defined in backend/routes/index.js

   # step1

     create a new file backend/routes/index.js that exports a new express router.


   # step2

     import the router in index.js and route all requests from /api/v1 to it 

  # step 4 

   
     1. create a new user router

        define a new router in backend/routes/user.js and import it in the index router.
  
        route all req that go the /api/v1/user to the user router.

     2. create a new user router
       
       import the userRouter in backend/routes/index.js so all requests to /api/v1/user get routed to the userrouter.


# step 5  Add cors, body parser and jsonwebtoken

# step 6 add backend auth routes 

# step 7 Middleware 

# step 8 user routes 
    update user information 
    or route to get users from the backend, filterable via firstname/lastname 

# step 9 create bank related schema 
 
      update db.js

# step 10  Transaction in databases

# step 11 initiliaze  balances on signup

# step 12  create a new router for account 

# step 13 balance and transfer endopoints 
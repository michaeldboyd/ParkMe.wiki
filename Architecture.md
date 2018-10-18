# Purpose
ParkMe aims to solve the problem of finding parking by letting people everywhere list their parking spaces in an app - effectively, AirBnb for parking. Our goal for the midterm demo is to list all parking spaces, their details, and have the ability to reserve a space. This document outlines the general architecture and structure of our application.

# Overall
![](https://github.com/michaeldboyd/ParkMe/blob/master/docs/architecture.png)

# Front End

# Back End / Database

## Technologies & Services
### Technologies
* Node.js
* Express
* PM2

### Services
* AWS Ec2
* AWS S3
* Firebase

## Hosting
To host the backend we'll be using an AWS EC2 t2.micro instance. It will be setup with a Bitnami AMI. This instance type is free for 12 months. In the future, when scaling, we will first move to a larger host before scaling horizontally. To monitor our host's processes we will use PM2. This is a great process manager for servers running Node.js.

## Database
We will be using Firebase initially as our database. It is easily scalable and has an API automatically setup for accessing and storing data. This will allow us to easily store and query: parking spots, users information and reservations.  If we have time, Firebase will also handle all of our user authentication for us. 

### Database Design
![alt text](https://github.com/michaeldboyd/ParkMe/blob/master/user_schema.png "ParkMe Schema Image")


### Database Glossary
#### users
The database contains the user's information who sign up for our service. Users are able to both rent and host parking spots.

| Field name      | description                          |
| ----------------| ------------------------------------ |
| user_id         | Unique id to identify users          | 
| first_name      | User's first name                    | 
| last_name       | User's last name                     | 
| email           | User's email                         | 
| zip_code        | Zip code of where the user resides (Ex: 56011 or 56011-1012)| 
| parking_spots []| This is an array of parking spots that the host rents out (see schema below) | 

#### parking_spots[ ]
This is the schema of the nested parking spot objects in an array within users. It contains parking spots that can be rented by users. Each parking spot contains information about itself such as cost, location, description, an image of the parking spot and availability. Parking spot availability is boolean based. The spot is either available or not available. 

| Field name      | description                                   |
| ----------------| --------------------------------------------- |
| parking_id      | Unique primary key to identify parking spots  | 
| cost_per_hour   | USD cost per hour to rent this parking spot   | 
| image_path      | S3 bucket and key path to image of the parking spot (Ex: bucket_name/key.img)| 
| description     | Text description of the parking spot and where it is located on owner's property| 
| street_address  | Parking spot's street address (Ex: 55 West 1000 North APT#506) | 
| city            | City where parking spot is located            | 
| state           | State where parking spot is located (Ex: "UT" not "Utah") | 
| zip_code        | Zip code of where the parking spot is (Ex: 56011 or 56011-1012)| 
| reserved        | This is a boolean that indicates whether the spot is available or taken| 

## API
Our RESTful API will be created by running Node.js and Express on our host. The API will allow the frontend to communicate with the backend who in turn controls access to the database. 

### API routes:

GET host_url/api/displayListings

This API call returns all parking_spot listings saved in the database. 


GET host_url/api/viewListing

This API call returns a specific parking_spot listing from the database when given a parking_id.


POST host_url/api/addListing

This API call takes the body of the POST request and adds a new parking_spot listing to a user in the database. The client is responsible for sending all the required information to create a new parking_spot listing.


POST host_url/api/reserveListing

This API call takes the body of the POST request and reserves a specific parking_spot. In the body, the client will send the parking_id and the user_id who will be reserving the parking spot. The backend will verify that the parking spot is available to reserve before responding with a 200 code. If the parking_spot cannot be reserved an error will be returned to the client. 


POST host_url/api/deleteListing

This API call takes the body of the POST request and deletes a specific parking_spot listing. In the body, the client will send the parking_id which should be deleted. The backend will then delete the parking_spot in the database. 



# Problems
* Understanding and maintaining consistency with implementation of Redux
* Proper Routing between views
* Clean and readable CSS when adding styles to components

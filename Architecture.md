# Purpose
ParkMe aims to solve the problem of finding parking by letting people everywhere list their parking spaces in an app - effectively, AirBnb for parking. Our goal for the midterm demo is to list all parking spaces, their details, and have the ability to reserve a space. This document outlines the general architecture and structure of our application.

# Overall
![](https://github.com/michaeldboyd/ParkMe/blob/master/docs/architecture.png)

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
| latitude        | Latitude coordinate of the parking spot address |
| longitude       | Longitude coordinate of the parking spot address |
| is_reserved     | This is a boolean that indicates whether the spot is available or taken| 

## API
Our RESTful API will be created by running Node.js and Express on our host. The API will allow the frontend to communicate with the backend who in turn controls access to the database. 

### API routes:

#### GET all listings
This API call returns a list of all parking_spot listings saved in the database. 
##### Request
```
GET http://3.16.22.45:3000/api/listings
```
##### Response (BODY)
```
{
    "listings": [
        {
            "id": 1,
            "owner_id": 1,
            "cost_per_hour": 30,
            "parking_image_path": "S3/parking/1234.img",
            "description": "Its a good spot. Spot is left side of driveway.",
            "street_address": "123 Party Ln.",
            "city": "Provo",
            "state": "UT",
            "zip": "84604",
            "latitude": 38.9146701,
            "longitude": -77.01264680000001,
            "first_name": "Jordan",
            "last_name": "Ferrell",
            "user_image_path": "S3/users/jordan.img",
            "is_reserved": 0
        },
        {
            "id": 2,
            "owner_id": 106,
            "cost_per_hour": 22,
            "parking_image_path": "https://s3.us-east-2.amazonaws.com/park-me/parking_spots/fake-images/Unilock_Burssels-Block-Entrance-and-Driveway.jpg",
            "description": "Lorem ipsum dolor amet shaman food truck bitters blog poutine everyday carry cardigan asymmetrical keytar. Taxidermy chia drinking vinegar post-ironic small batch poutine fixie fanny pack mixtape pok pok tumblr lyft man bun letterpress unicorn.",
            "street_address": "7860 Pouros Neck",
            "city": "Nolantown",
            "state": "Ohio",
            "zip": "73570",
            "latitude": 38.9146701,
            "longitude": -77.01264680000001,
            "first_name": "Charles",
            "last_name": "Lopez",
            "user_image_path": "https://s3.us-east-2.amazonaws.com/park-me/users/blank-profile-picture.png",
            "is_reserved": 1
        }]
}
```

#### GET single listing
This API call returns a specific parking_spot listing from the database when given a parking_id in the url.
##### Request
```
GET http://3.16.22.45:3000/api/listing/$PARKING_ID
```
##### Response (BODY)
```
{
    "listing": {
        "id": 10,
        "owner_id": 443,
        "cost_per_hour": 17,
        "parking_image_path": "https://s3.us-east-2.amazonaws.com/park-me/parking_spots/fake-images/how-to-fill-driveway-cracks.35.jpg",
        "description": "Lorem ipsum dolor amet shaman food truck bitters blog poutine everyday carry cardigan asymmetrical keytar. Taxidermy chia drinking vinegar post-ironic small batch poutine fixie fanny pack mixtape pok pok tumblr lyft man bun letterpress unicorn. Irony iPhone VHS organic shoreditch. Hoodie biodiesel pabst, kinfolk waistcoat pitchfork locavore viral hammock. Raw denim literally waistcoat deep v vexillologist poutine sustainable lomo YOLO single-origin coffee gentrify shaman bicycle rights artisan narwhal. IPhone hexagon food truck ethical selvage copper mug, whatever deep v vexillologist edison bulb enamel pin offal palo santo.",
        "street_address": "226 Graham Wall",
        "city": "Morarton",
        "state": "Louisiana",
        "zip": "22177",
        "latitude": 38.9146701,
        "longitude": -77.01264680000001,
        "is_reserved": 1
    }
}
```

#### POST new user
This API call creates a new user. It takes the body of the POST request and creates a new user in the database.

##### Request
```
POST http://3.16.22.45:3000/api/user
```
##### Example Request Body:
```
{
        "first_name": "Brian",
        "last_name": "Otte",
        "email": "brian@alaska.com",
        "password_hash": "blachalsdkfalsdhfaodfhaosdfh1471982349123419236",
        "user_image_path": "https://s3.us-east-2.amazonaws.com/user/brian.jpg",
        "zip": "99019"
}
```

#### POST new single listing
This API call takes the body of the POST request and adds a new parking_spot listing to a user in the database. The client is responsible for sending all the required information to create a new parking_spot listing.

##### Request
```
POST http://3.16.22.45:3000/api/listing
```
##### Example Request Body:
```
{
	"owner_id": 100,
        "cost_per_hour": 20,
        "image_path": "https://s3.us-east-2.amazonaws.com/park-me/parking_spots/fake-images/how-to-fill-driveway-cracks.35.jpg",
        "description": "Lorem ipsum dolor amet shaman food truck bitters blog poutine everyday carry cardigan.",
        "street_address": "226 Lindsey Wall",
        "city": "Langley",
        "state": "Washington",
        "zip": "22177"
}
```

#### POST new reservation
This API call takes the body of the POST request and reserves a specific parking_spot. In the body, the client will send the parking_id and the user_id who will be reserving the parking spot. The backend will verify that the parking spot is available to reserve before responding with a 200 code. If the parking_spot cannot be reserved an error will be returned to the client. 

##### Request
```
POST http://3.16.22.45:3000/api/reservation
```
##### Example Request Body:
```
{
        "renter_id": 100,
        "spot_id": 55,
        "start_datetime": 5555590000,
        "end_datetime": 5555990419,
        "is_cancelled": 0
}
```

#### PUT reserves or unreserve a parking_spot
This API call reserves and unreserve a parking spot. The parking spot id is given in the URL and in the body of the PUT request it says whether to reserve (1) or unreserve (0) that parking spot. A boolean of 0 or 1 is used.

##### Request
```
PUT http://3.16.22.45:3000/api/listing/$PARKING_ID
```
##### Example Request Body:
```
{
        "is_reserved": 1
}
```

#### DELETE new reservation
This API call deletes a specific reservation when given the reservation id in the url.

##### Request
```
DELETE http://3.16.22.45:3000/api/reservation/$RESERVATION_ID
```

# Problems
* Understanding and maintaining consistency with implementation of Redux
* Proper Routing between views
* Clean and readable CSS when adding styles to components

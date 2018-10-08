# Core Requirements:
* Users can view a list of available parking spaces
* Sellers can add a new listing for a parking space using an "add" button found on the listings page
* The "add" button brings up a form to specify photo, location, and price
* Initially Users and Sellers will have the same read/write privileges until authentication and roles are added
* Users can select a parking space and reserve it for a specified amount of time (given start and end time)
* A listing has a picture of the spot, a title referencing its location, status and a price
* Listing items preview location picture and price
* Listing pictures can be uploaded from the phone’s camera
* The app is accessible through iOS and Android
* Listing statuses are updated in real-time so two users can’t book the same spot
* Pop-up error dialogs will be used to communicate errors to users (double booking, server error)

# 11/12
Barebones app that displays list of parking spaces. Parking space can be selected and reserved and unreserved. Parking spaces can also be added using a basic form. Any user can do all of the above.

# 12/10
Iteration on app adding in some additional features from below (authentication, roles and a backend not dependent on Firebase). Would also like to sharpen UI and add support for reserving between specific times.

# Additional Features (Potentially out of scope):
* Authentication and logging in to view others’ parking spaces
* Customers can reserve an available parking space
* Parking listings have a geolocation feature using Google Maps to pinpoint the location
* Customers can define their location
* Customers will be charged on a credit card/venmo/paypal account for parking spaces
* Customers can search for parking spaces near their location using Google Maps
* Sellers can upload picture of spot and add arrows and markup to explain where to park

# Stories:
* User opens iOS app, selects available spot and reserves it from 10:00am to 10:55am
* Seller opens Android app and adds a listing for a parking spot that includes photo, location, and price per hour



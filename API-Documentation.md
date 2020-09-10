_InsertACoolNameHere - IIIT Una - Hacksagon2020_

## Idea
The API is currently hosted on repl.it and will be moved to AWS or heroku after all the work is finished. It has basic endpoints for the usage of the application and uses firebase for the database. 

The idea and process behind making the API is to make it modular, systematic. It is built keeping in mind the top-down approach. Starting with the API view, we moved downwards to the lower level functions. The advantage is that you get the idea of what you are doing, thus laying a basic layout and you can also add other options/features easily later on.

## Endpoints

### 1. / 
(`GET`)
Get the homepage. Only shows InsertACoolNameHere for testing that the API is up and running

### 2. /nearby 
(`GET`)
Get all the nearby unsafe areas

Example URL: /nearby?lat=LATITUDE&long=LONGITUDE

### 3. /routes 
(`GET`)
Find unsafe areas between two points

Example URL: /routes?lat1=LATITUDE&long1=LONGITUDE&lat2=LATITUDE&long2=LONGITUDE

### 4. /sos
(`GET`)
Send SOS at the current location

Example URL: /sos?lat=LATITUDE&long=LONGITUDE&phone=PHONE_NUMBER

### 5. /crime 
(`GET`)
Mark a crime that occured at current location

Example URL: /crime?lat=LATITUDE&long=LONGITUDE

## 6. /register 
(`GET`)
Register a new hospital or police station

Example URL: /register?lat=LATITUDE&long=LONGITUDE&email=EMAIL
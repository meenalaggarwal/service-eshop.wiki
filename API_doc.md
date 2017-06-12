## API

Here is the documentation of all the APIs available in eshopping service.

## Users

### 1. Register User
**Description:**  Add user to system.

**Method:**  POST

**URL:**  
   ```
      /users/register
   ```

**Request Body:**  
   ```
      {
           "username": <username>,
           "password": <password>,
           "email": <email>
      }
   ```
**Response Body:**  
   ```
      {
           "_id": <Objectid>,
           "username": <username>,
           "password": <password>,
           "email": <email>
      }
   ``` 

### 2. Login User/ Get User Token
**Description:**  Login user to system/ Get access token for a user.

**Method:**  POST

**URL:**  
   ```
      /users/login
   ```

**Request Body:**  
   ```
      {
           "username": <username>,
           "password": <password>
      }
   ```
**Response Body:**  
   ```
      {
           "access_token": <token>
      }
   ``` 

## Products : Below API requires authorization header with access token fetched from above API.

### 1. Add Product
**Description:**  Add product to system.

**Method:**  POST

**URL:**  
   ```
      /products
   ```

**Request Body:**  
   ```
      {
          "name": string,
          "quantity": number,
          "brand": string,
          "price": number,
          "details": string,
          "category": string,
          "color": string,
          "sizeAvail": array
      }
   ```
**Response Body:**  
   ```
      {
          "_id": <objectid>
          "name": string,
          "quantity": number,
          "brand": string,
          "price": number,
          "details": string,
          "category": string,
          "color": string,
          "sizeAvail": array
      }   
   ``` 

### 2. Get Products
**Description:**  Get products from system.

**Method:**  GET

**URL:**  
   ```
      /products
   ```

**Request Query: (Optional)**    
   ```
      search=key1:value1,key2:value2
   ```

**Response Body:**  
   ```
     [{
          "_id": <objectid>
          "name": string,
          "quantity": number,
          "brand": string,
          "price": number,
          "details": string,
          "category": string,
          "color": string,
          "sizeAvail": array
     }]  
  ``` 

### 3. Get a Product
**Description:**  Get a product from system.

**Method:**  GET

**URL:**  
   ```
      /products/{productid}
   ```

**Response Body:**  
   ```
     {
          "_id": <objectid>
          "name": string,
          "quantity": number,
          "brand": string,
          "price": number,
          "details": string,
          "category": string,
          "color": string,
          "sizeAvail": array
     }  
  ``` 

### 4. Update a Product
**Description:**  Update product to system.

**Method:**  PUT

**URL:**  
   ```
      /products/{productid}
   ```

**Request Body:**  
   ```
      {
          "name": string,
          "quantity": number,
          "brand": string,
          "price": number,
          "details": string,
          "category": string,
          "color": string,
          "sizeAvail": array
      }
   ```
**Response Body:**  
   ```
      {
          "_id": <objectid>
          "name": string,
          "quantity": number,
          "brand": string,
          "price": number,
          "details": string,
          "category": string,
          "color": string,
          "sizeAvail": array
      }   
   ```

### 5. Delete Product
**Description:**  Add product to system.

**Method:**  POST

**URL:**  
   ```
      /products/{productid}
   ```
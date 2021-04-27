This documentation serves as a short intro to GraphQL and a way of interacting with the Nelly's List backend. 

# Retrieving Information

In order to get information out of the backend, you may do the following.

## 1) POST Request

**Endpoint**: 

`/api/graphql`

**Body**: 

    { "query": "{ ads { id, title, price, description, photo, condition, email, zipCode, modifiedDate, createdDate } }" }

**Headers**: 
    
    {
      'Content-Type': 'application/json',
      'Accept': 'application/json'
    }

**Sample Request**: 
```
var request = require('request');
var options = {
  'method': 'POST',
  'url': 'localhost:5001/api/graphql',
  'headers': {
    'Content-Type': 'application/json',
    'Accept': 'application/json'
  },
  body: JSON.stringify({"query":"{ ads { id, title, price, description, photo, condition, email, zipCode, modifiedDate, createdDate } }"})

};
request(options, function (error, response) {
  if (error) throw new Error(error);
  console.log(response.body);
});
```

**Sample Response**:
```
{
    "data": {
        "ads": [
            {
                "id": "26955cee-a010-4131-b15a-1b2c18863741",
                "title": "Air Jordans 1",
                "price": 100,
                "description": "Satin red Air Jordan 1 (Mens). Size 10.5",
                "photo": "http://res.cloudinary.com/drtxi16qr/image/upload/v1619205589/nellys_list/oejev91bqfhox5j6bbc5.jpg",
                "condition": "New",
                "email": "john@gmail.com",
                "zipCode": "94591",
                "modifiedDate": "2021-04-23 19:19:50",
                "createdDate": "2021-04-23 19:19:50"
            }
        ]
    }
}
```

(Technically, you can send a GET request as well, but you should not be sending a request body with GET requests, which are necessary to interface with GraphQL. You can, but you shouldn't.)

## 2) GraphQL Queries

Using a GraphQL client, send queries to `/api/graphql`

**Sample Query**:
```
{ ads { id, title, price, description, photo } }
```
**Sample Response**:
```
{
    "data": {
        "ads": [
            {
                "id": "26955cee-a010-4131-b15a-1b2c18863741",
                "title": "Air Jordans 1",
                "price": 100,
                "description": "Satin red Air Jordan 1 (Mens). Size 10.5",
                "photo": "http://res.cloudinary.com/drtxi16qr/image/upload/v1619205589/nellys_list/oejev91bqfhox5j6bbc5.jpg"
            },
            {
                "id": "4adb5800-1448-4ad5-bcb9-cbc9299fce83",
                "title": "Used Tires x4",
                "price": 50,
                "description": "15”16”17”18”19”20” ALL SIZE TIRES AVAILABLE",
                "photo": "http://res.cloudinary.com/drtxi16qr/image/upload/v1619205802/nellys_list/lnrmvs6be93vlg29ioes.jpg"
            }
        ]
    }
}

```

## 2) GraphiQL Queries

Visit the `/api/graphql` in any browser to interact with the GraphiQL IDE.

If say you wanted to search a particular ad by ID, you'd do the following.

![](https://i.imgur.com/VAFdpW7.png)

Press the "play" button...

![](https://i.imgur.com/KYvThEn.png)

# Query Parameters

| Parameter | Description |
| --- | --- |
| id | Unique uuid for the ad |
| title | Title of the ad |
| price | Integer price of the item |
| description | Description of the item |
| photo | cloudinary URL for the item image |
| condition | Denotes the state of the item (old/new) |
| email | Lister email |
| zipCode | Location of the lister |
| modifiedDate | The last time in UTC when this listing was modified |
| createdDate | The time in UTC when this listing was created |
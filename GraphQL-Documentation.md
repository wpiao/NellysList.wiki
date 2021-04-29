This documentation serves as a short intro to GraphQL and a way of interacting with the Nelly's List backend. 

# Retrieving Ad Information

In order to get information out of the backend, you may do the following.

### 1) POST - (query ad/ads)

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

### 2) GraphQL - query ads/ad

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

### 3) GraphiQL - query ad/ads

Visit the `/api/graphql` in any browser to interact with the GraphiQL IDE.

If say you wanted to search a particular ad by ID, you'd do the following.

![](https://i.imgur.com/VAFdpW7.png)

Press the "play" button...

![](https://i.imgur.com/KYvThEn.png)

# Creating an Ad

To create an ad, same as getting ad information, you can send a POST request or a GraphQL request.

In POST, the endpoint and request headers are the same, but your body will be slightly different.

### 1) POST - createAd mutation

```
{"query":"mutation {\n  createAd(title: \"glove\", price: 50, description: \"it's a glove\", condition: \"old\", email: \"jim@mailemail.com\", zipCode: \"45392\") {\n    id\n    title\n    description\n    price\n    photo\n    condition\n    email\n    zipCode\n    modifiedDate\n    createdDate\n  }\n}","variables":{}}
```

### 2) GraphQL/GraphiQL - createAd mutation

In a GraphQL request, this is what you'll enter:

```
mutation {
  createAd(title: "glove", price: 50, description: "it's a glove", condition: "old", email: "jim@mailemail.com", zipCode: "45392") {
    id
    title
    description
    price
    photo
    condition
    email
    zipCode
    modifiedDate
    createdDate
  }
}
```

Your sample response should look like this. In the above mutation, we specified that we want every single field back after this operation has been completed, but you can decide to retrieve as many or as few fields as you like.

```
{
    "data": {
        "createAd": {
            "id": "0f8ea6d9-d901-4798-bf00-6427e3ed9589",
            "title": "glove",
            "description": "it's a glove",
            "price": 50,
            "photo": null,
            "condition": "old",
            "email": "jim@mailemail.com",
            "zipCode": "45392",
            "modifiedDate": "2021-04-28 16:44:46",
            "createdDate": "2021-04-28 16:44:46"
        }
    }
}
```

# Updating an Ad

If you have the id for an Ad, then you can update any of the fields that you like. The updateAd mutation takes in required ID and optional any other field (except modifiedDate, createdDate), and will return your updated ad. If the ad was not found, an error response will be sent. 

### 1) POST - updateAd mutation

All of the fields specified are fields that are available in the response data. So while updateAd requires you to put in id, you may request that every field (id, title, price, etc) comes back in the response. If any of the optional information was provided and it differs at all from the stored value, the modifiedDate will be updated. 

```
# this mutation updates the price, and returns all the fields of the ad. 
{"query":"mutation {\n  updateAd(id: \"8db285a-69d7-4d8a-9c28-d0472207fce9\", price: 10) {\n    id title price description photo condition email zipCode modifiedDate \n  }\n}\n","variables":{}}

```

### 2) GraphQL/GraphiQL - updateAd mutation

```
mutation {
  updateAd(id: "88db285a-69d7-4d8a-9c28-d0472207fce9", price: 10) {
    id title price description photo condition email zipCode modifiedDate 
  }
}
```

**Sample Response**

```
{
    "data": {
        "updateAd": {
            "id": "88db285a-69d7-4d8a-9c28-d0472207fce9",
            "title": "Banana",
            "price": 10,
            "description": "This is a banana",
            "photo": "http://res.cloudinary.com/drtxi16qr/image/upload/v1619208359/nellys_list/vevkivfjsmamn0shougw.jpg",
            "condition": "Old",
            "email": "banana@banana.com",
            "zipCode": "94112",
            "modifiedDate": "2021-04-28 20:11:23"
        }
    }
}
```

**Sample Error**

```
{
    "errors": [
        {
            "message": "Ad not found, please check ID.",
            "locations": [
                {
                    "line": 2,
                    "column": 3
                }
            ],
            "path": [
                "updateAd"
            ]
        }
    ],
    "data": {
        "updateAd": null
    }
}
```

# Deleting an Ad

Deleting an Ad works similarly to the update operation. You provide an id, and if your request is fulfilled, then you should receive the deleted aid in the response.

### 1) POST - deleteAd mutation

```
{"query":"mutation {\n  deleteAd(id: \"8db285a-69d7-4d8a-9c28-d0472207fce9\") {\n    id title price description photo condition email zipCode modifiedDate \n  }\n}\n","variables":{}}
```

### 2) GraphQL/GraphiQL - deleteAd mutation

```
mutation {
  deleteAd(id: "88db285a-69d7-4d8a-9c28-d0472207fce9") {
    id title price description photo condition email zipCode modifiedDate 
  }
}
```

**Sample Response**

```
{
    "data": {
        "deleteAd": {
            "id": "88db285a-69d7-4d8a-9c28-d0472207fce9",
            "title": "Banana",
            "price": 10,
            "description": "This is a banana",
            "photo": "http://res.cloudinary.com/drtxi16qr/image/upload/v1619208359/nellys_list/vevkivfjsmamn0shougw.jpg",
            "condition": "Old",
            "email": "banana@banana.com",
            "zipCode": "94112",
            "modifiedDate": "2021-04-28 20:11:23"
        }
    }
}
```

**Sample Error**

```
{
  "errors": [
    {
      "message": "Ad not found, please check ID.",
      "locations": [
        {
          "line": 2,
          "column": 3
        }
      ],
      "path": [
        "deleteAd"
      ]
    }
  ],
  "data": {
    "deleteAd": null
  }
}
```

# Query Parameters
The following table designates which fields can be specified for the requesting operation, EG, when calling the createAd mutation, you need a title, description, email, zipCode, condition, but photo, price are optional, and id is not applicable. 

| Parameter | Description | createAd | updateAd | deleteAd | query Ad | Type |
| --- | --- | --- | --- | --- | --- | --- |
| id | Unique uuid for the ad | N/A | Required | Required | Required | string |
| title | Title of the ad | Required| Optional | N/A | N/A | string |
| price | Integer price of the item | Optional | Optional | N/A | N/A | number |
| description | Description of the item | Required | Optional | N/A | N/A | string |
| photo | cloudinary URL for the item image | Optional | Optional | N/A | N/A | string |
| condition | Denotes the state of the item (old/new) | Required | Optional | N/A | N/A | string |
| email | Lister email | Required | Optional | N/A | N/A | string |
| zipCode | Location of the lister | Required | Optional | N/A | N/A | string |
| modifiedDate | The last time in UTC when this listing was modified | N/A | N/A | N/A | N/A | string |
| createdDate | The time in UTC when this listing was created | N/A | N/A | N/A | N/A | string |
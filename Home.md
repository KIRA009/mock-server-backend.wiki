
## DATABASE SCHEMA

![DATABASE SCHEMA](https://imgur.com/gCRtkOI.png)

## API ENDPOINTS
### Get base endpoints
- url - /api/base-endpoints/get/
- method - GET
- request body - null
- example response body
	```
	{
	  "baseEndpoints": [
	    {
	      "endpoint": "/user",
	      "id": 4
	    },
	    {
	      "endpoint": "/hola",
	      "id": 1
	    }
	  ]
	}
	```
### Add base endpoint
- url - /api/base-endpoint/add
- method - POST
- request body
	```
	{
		"endpoint": "/user"
	}
	```
- response body
	```
	{
		"id": 4
	}
	```
### Get relative endpoints
- url - /api/relative-endpoints/get/\<int:base_endpoint_id>/
- method - GET
- request body - null
- response body
	```
	{
	  "relativeEndpoints": [
	    {
	      "base_endpoint": 4,
	      "regex_endpoint": "/profile/",
	      "endpoint": "/profile/",
	      "method": "GET",
	      "meta_data": {
	        "num_pages": 1,
	        "is_paginated": false,
	        "records_per_page": 1
	      },
	      "id": 6,
	      "fields": [],
	      "url_params": []
	    },
	  ]
	}
	```
### Add relative endpoint
- url - /api/relative-endpoint/add/
- method - POST
- request body
	```
	{
		"id": 4,
		"endpoint": "/info/:id",
		"method": "GET"
	}
	```
- response body
	```
	{
		"id": 4,
		"regex_endpoint": "/info/<id>/",
		"url_params": ["id"]
	}
	```
### Get schemas
- url - /api/schemas/get/
- method - GET
- request body - null
- response body
	```
	{
	  "schemas": [
	    {
	      "name": "user",
	      "schema": {
	        "college": {
	          "id": "number",
	          "name": "string"
	        },
	        "name": "string",
	        "phone": "string"
	      }
	    }
	  ]
	}
	```
### Add schema
- url - /api/schema/add/
- method - POST
- request body
	```
	{
		"name": "college",
		"fields": {
			"id": "number",
			"name": "string"
		}
	}
	```
- response body
	```
	{}
	```
### 

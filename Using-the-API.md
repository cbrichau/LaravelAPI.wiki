Here's how to make a request to the API and use its response.

> The illustrations were made using Insomnia (https://insomnia.rest/) and Swagger (http://localhost/api/documentation)

- [Requests](#requests)
   - [Headers](#headers)
   - [Authentication](#authentication)
   - [Payloads](#payloads)
- [Responses](#responses)

# Requests

## Headers

* All requests must include the `Accept: application/json` header.
* POST, PUT and PATCH requests must also include the `Content-Type: application/json` header.

If omitted, the API will return this `400 Bad Request` error:

```json
{
	"success": false,
	"errors": {
		"MISSING_HEADER_ACCEPT": "Requests to the API must include the \"accept = application\/json\" header.",
		"MISSING_HEADER_CONTENT_TYPE": "POST, PUT and PATCH requests to the API  must include the \"content-type = application\/json\" header."
	}
}
```

| *Add the headers manually in your script or API tool (e.g. Insomnia)* |
|:--:| 
| ![image](https://user-images.githubusercontent.com/47520641/208898391-1b611da7-b633-469c-9a6a-06cc28f30af2.png) | 

| *Swagger takes care of the headers itself, you just need to hit "Execute"* |
|:--:| 
| ![image](https://user-images.githubusercontent.com/47520641/208899738-3aa89f4f-5273-4c3b-b9a0-ba5bba641a7d.png) | 

## Authentication

All endpoints except the authentication ones (i.e. `/api/auth/sign-up` and `/api/auth/sign-in`) must include a valid bearer token obtained from a successful sign-up or sign-in request.

If omitted, the API will return this `401 Unauthorized` error:

```json
{
	"message": "Unauthenticated."
}
```
| *Adding the token in Insomnia* |
|:--:|
| ![image](https://user-images.githubusercontent.com/47520641/208900876-b11124aa-65af-43e7-a13d-ce8fd8396896.png) | 

| *In Swagger, click "Authorize" in the top right corner of the page, then type "Bearer " followed by the token* |
|:--:|
| ![image](https://user-images.githubusercontent.com/47520641/208901153-8b3fb2e7-3edb-42d8-8363-00ced95c52f4.png) | 

## Payloads

When required, payloads must be in JSON format.

A missing or invalid payload will return a `400 Bad Request` error.

| *Swagger provides a payload example for each endpoint.* |
|:--:|
| ![image](https://user-images.githubusercontent.com/47520641/208902416-e1fdf4d1-097f-43ef-840a-e1464d1b27ba.png) | 

| *Swagger also provides the list of potential 400 errors for each endpoint.* |
|:--:|
| ![image](https://user-images.githubusercontent.com/47520641/208902815-84b5164d-2c2e-40be-b14c-cac5f4e2b412.png) | 

# Responses

All responses are formated in JSON (except when downloading a `.csv` report).

| *Swagger provides an example of a successful response's content for each endpoint.* |
|:--:|
| ![image](https://user-images.githubusercontent.com/47520641/208903440-10ef106b-2e4f-486a-b3d7-3b8767ede5b1.png) | 
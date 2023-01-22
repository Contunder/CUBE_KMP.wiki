# REGISTER TO API

* Entry point for login : /api/auth/register
* In JSON (example at bottom)
* By default your hare a simply user for change in Admin for this time you have to change value in database user_role

## Exemple :

`{`  
`  "name":"",`  
`  "lastName":"",`  
`  "birthday":"1998-10-06",` Format de date à respecter  
`  "address":"",`  
`  "zipCode":,`  
`  "city":"",`  
`  "email":"",`  
`  "password":""`  
`}`

## Response :  
User registered successfully!.  

# LOGIN TO API

* Entry point for login : /api/auth/login
* In JSON (example at bottom)
* Use Bearer token and past the api key

## Exemple :

`{`  
`  "userEmail":"",`  
`  "password":""`  
`}`  

## Response :

`{`  
`  "accessToken": "eyJhbGciOiJI2jrskm5NGk4Bky8Xzr7C74YLt_TmHs9I7VG-WV",`  
`  "tokenType": "Bearer"`  
`}`  

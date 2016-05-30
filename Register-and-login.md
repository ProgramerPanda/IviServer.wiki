Register new user:

POST http://localhost:3000/api/v1/users/sign_up

`{
"first_name":"Kathy", `
`"last_name":"Sierra", `
`"profile_name":"sierra_official", `
`"email":"sierra@a.com", `
`"password":"12345678", `
`"password_confirmation":"12345678"
}`

Login and get User Token:

POST http://localhost:3000/oauth/token

`{"client_id":"AppID", "client_secret":"Secret", "grant_type":"password", "password":"12345678", "username":"sierra@a.com"}`
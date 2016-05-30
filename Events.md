# Add event

POST http://localhost:3000/api/events/do_event
 
Add header: `'Authorization: Bearer <token>' `

`'{"location":"Wisla", "describe":"2 za 1","discount":50, "store":"empik"}'`

# Delete event

DELETE http://localhost:3000/api/events/delete_event/1

Add header: `'Authorization: Bearer <token>' `

# Update event

PUT http://localhost:3000/api/events/update_event

Add header: `'Authorization: Bearer <token>' `

`{"id":1,"location":"Wisla", "describe":"2 za 1"}`

# Find Event

`GET http://localhost:3000/api/events/find_event/<location>`

Add header: `'Authorization: Bearer <token>' `



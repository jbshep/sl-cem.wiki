GET /api/search

POST /api/search

GET /api/burial-summary
  returns summary objects
  sample:
`            { "id"         : 3,`
              `"first_name" : "John",`
              `"last_name"  : "Steinkamp",`
              `"birth_date" : "1959?",`
              `"death_date" : "June 20, 2006" };`

POST /api/update-burial
   parameters (multi-part):
     id
     lat
     lng
     headstone_img
   returns "ok" or "error"
   
POST /api/img-upload

GET /api/img-download/:id

GET /api/db-backup

POST /api/db-restore
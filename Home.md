Welcome to the eats wiki!

## User workflow

Homepage: https://wireframe.cc/Dkd1Tx  
- GET "/eats/"  

Find Near Me: https://wireframe.cc/eww3sq  
- GET "/eats/find"  

View a List: https://wireframe.cc/kbF8ew  
- POST "/eats/list/new" 
- GET "/eats/list/:id"  
 
Add new place: https://wireframe.cc/vyaj69   
- POST "/eats/list/:id/place/new"  
- GET "/eats/list/:id"/place/:id or "/eats/place/:id"

## UI Framework

TBD  

## APIs
### Google Maps

- Restaurant Location
- User Location (current or entered)
- Distance from user to restaurants
- Search/autocomplete restaurant search (when adding new restaurant to list)
- Map/directions to restaurant (visual or external link)
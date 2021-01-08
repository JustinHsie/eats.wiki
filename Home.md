Welcome to the eats wiki!

## Features

### Core functionality  
A user can:

- Search for a location (ex: restaurant) and save it to a list
- Use their current location/enter a location to get the closest restaurants on the list
- Get directions/map to the restaurants

### Additional features  
A user can:

- Create multiple lists and conduct search in a specific list
- Customize title, description, and personal rating when saving a restaurant
- Share lists with other users (by clicking 'share' and searching for the user they want to share with, they can request to 'send' it to them. The other user can then 'accept' the list and it will be imported into their account)
- Import lists from other users
- Comment on/interact with other users' lists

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

## Models

- User (lists, restaurants)
- Restaurant (location, notes, personal rating)
- Lists of Restaurants (restaurants, comments)

## UI Framework

TBD  

## APIs
### Google Maps

- Restaurant Location
- User Location (current or entered)
- Distance from user to restaurants
- Search/autocomplete restaurant search (when adding new restaurant to list)
- Map/directions to restaurant (visual or external link)
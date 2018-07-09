# Routes


## HTML
`GET` / `StaticPagesController#root`


## # API Endpoints

### Events 
`GET /api/events` - homepage - displays event information for location
`GET /api/events/:id` - returns event page

### Artists
`GET /api/artists/:id` - returns artist show page

### Venues
`GET /api/venues/:id` - returns venue show page

### Users 
`GET /api/users/:id` - returns user show page

`POST /api/users/:id` - creates a user

### RSVPs
`POST /api/events/:event_id/rsvp` - users can rsvp to an event

`DELETE /api/events/:event_id/rsvp` - users can un-rsvp from an event


### Tracks
`POST /api/artists/:artist_id/track` - users can track an artist 
 
`DELETE /api/artists/:artist_id/track` - users can un-track an artist

### Session
* Modal

## Front End Routes 

* `/` - event index, homepage
* `/user` - user page
* `/artists/:artistId` - artist page
* `/events/:eventId` - event page
* `/venues/:venueId` - venue page
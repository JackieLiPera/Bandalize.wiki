** Functional Component Hierarchy

* Root
   + App
     + Nav Bar 
     + Main View
     + Footer 

** Nav Bar 

+ Nav Bar
  + Logo 
  + Search bar 
  + User authentication --> Session button container/ session button
     + State: `session`

** Session 

  + SessionFormContainer + SessionForm
  + Route: session/new + session/create
    + State: errors.login

[[https://imgur.com/uKGQvjJ]]


** Main View Page

+ Event Index Container + Event Index
  + Route: events/index
  + State: events[:id] 
  + Components: 
     + EventIndexItem 
        + State: events[:id], artists[:id]
+ News Index Container 
  + not sure this will be implemented
+ Genre Index Container
  + not sure this will be implemented

[[https://imgur.com/149Cvfy]]


** Artist View Page

+ Artist Show Container 
  + Route: artist/:artistId
  + State: artists[:id]
  + Components: 
     + ArtistIndexItem 
     + Artist Track Button
+ Artist Event Container
  + Route: artists/:artistId 
  + State: artists[:id], events[:id]
  + Components: 
     + EventIndexItem 
     + RSVP button 
+ BONUS : Streaming Container 

[[https://imgur.com/7vnDL9u]]

** User View Page

+ Tracked Artist Events Container 
  + Route: users/:usersId
  + State: users[id], artists[:id], events[:id]
  + Component: 
     + EventIndexItem
+ Tracked Artist Container 
  + Route: users/:usersId
  + State: users[:id], artists[:id]
  + Component: 
     + ArtistIndexItem
+ RSVP Container
  + Route: users/:usersId
  + State: users[:id], events[:id]
  + Component: 
    + RSVPedEventIndexItem

[[https://imgur.com/PE2iFzw]]

** Artist Search

  + Artist Search Container + Artist search index 
  + State: UI
  + Components:
     + ArtistSearchIndexItem
     + State: none (will be made with separate ajax)

[[https://imgur.com/hDISXog]]
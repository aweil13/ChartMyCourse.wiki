```{
    entities: {
        users: {
            1 : {
             id: 1,
             username: "aweil13",
             email: "aleweil13@academy.io"
            },
            2 : {
             id: 2,
             username: "marcotorre88",
             email: "marcobaby@yahoo.com"
            }
          },
         courses: {
            1: {
              id: 1,
              creatorId: 2,
              name: "Central Park Upper East Side",
              distance: 3.0,
              description: "A lovely, easy run around the reservoir."  
           }
            2: {
               id: 2,
               creatorId: 1,
               name: "Prospect Park",
               distance: 2.0,
               description: "Quick but intense run through Prospect Park."  
           }
         },
         comments: {
             1: {
              id: 1,
              commenterId: 2,
              courseId: 1,
              body: "I nearly died, great run!" 
            } 
         },
         friends: {
             1: {
              id: 1,
              userId: 1,
              friendId: 2 
            } 
         },
       errors: {
         login: ["Incorrect username or password"]
       },
       session: {currentUser: 2}
     }
     
```
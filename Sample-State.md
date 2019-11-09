```javascript
entities: {
    users: {
        1: {id: 1,
            email: "mariko@gmail.com", 
            firstName: "mariko",            
            lastName: "kai",
            boardIds: [1],
            followUserIds: [2]
        },
        2: {id: 2,
            email: "james@gmail.com",
            firstName: "james",
            lastName: "bruno",
            boardIds: [],
            followedUserIds: [1]
        }
    },
    boards: {
        1: {
            id: 1, 
            name: "Kids Craft",
            category_id: "Craft",
            cover_id: 1,
            secret: false,
            pinIds: [2],
            userid: 1
        }
        2: {
            id: 2, 
            name: "Home Decor",
            category_id: "Home",
            cover_id: 2,
            secret: true,
            pinIds: [1, 2],
            userid: 1
        }
    },
    pins: {
        1: {
            id: 1, 
            details: "Halloween pumpkin craft",
            boardId: 1,
            userId: 1,
           }
        2: {
            id: 2, 
            name: "Mantel decor",
            boardId: 2,
            userId: [1, 2] 
        }
    },
  ui: {
      loading: true/false,
      modal : 'signup'
  },
  errors: {
      auth: ["Invalid username and/or password"],
      pin: ["Pin has already been added to board!"]
  },
  session: { 
      id: 1 
  }
}
```
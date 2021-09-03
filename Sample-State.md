```javascript 
{
  entities: {

    users: {

        1: {
            id: 1,
            username: "hesterbrown",
            email: "hesterbrown@aim.com"
        },

        2: {
            id: 3,
            username: "besthacker",
            email: "besthacker@gmail.com"
        },

        3: {
            id: 3,
            username: "waj919",
            email: "waj919@gmail.com"
        }
    },
    servers: {

        1: {
            id: 1,
            creatorId: 3,
            name: "Gaming"
        },

        2: {
            id: 2,
            creatorId: 1,
            name: "Study"
        },

        3: {
            id: 3,
            creatorId: 2,
            name: "Leisure"
        }

    },
    channels: {
        
        1: {
            id: 1,
            serverId: 1,
            name: "general"
        },

        2: {
            id: 2,
            serverId: 2,
            name: "general"
        },

        3: {
            id: 3,
            serverId: 3,
            name: "general"
        },

        4: {
            id: 4,
            serverId: 1,
            name: "league of legends"
        },

        5: {
            id: 5,
            serverId: 1,
            name: "warzone"
        },

        6: {
            id: 6,
            serverId: 2,
            name: "Chemistry"
        },

        7: {
            id: 7,
            serverId: 3,
            name: "Chilling"
        }

    },

    messages: {

        1: {
            id: 1,
            authorId: 3,
            chatId: 1,
            body: "aram?",
            createdAt: 2021-09-01 00:00:00,
            edited: false
        },

        2: {
            id: 2,
            authorId: 2,
            chatId: 1,
            body: "down!",
            createdAt: 2021-09-01 00:00:00,
            edited: false
        },

        3: {
            id: 3,
            authorId: 1,
            chatId: 2,
            body: "who’s down to study?",
            createdAt: 2021-09-01 00:00:00,
            edited: false
        },

        4: {
            id: 4,
            authorId: 2,
            chatId: 2,
            body: "what do you want to study?",
            createdAt: 2021-09-01 00:00:00,
            edited: false
        },

        5: {
            id: 5,
            authorId: 3,
            chatId: 3,
            body: "let’s go to the park to relax and have a picnic",
            createdAt: 2021-09-01 00:00:00,
            edited: false
        }
    },

    friends: {
        1: {
            id: 1,
            userId: 1,
            friendId: 2
        },
        2: {
            id: 2,
            userId: 2,
            friendId: 1
        }
    },

    usersServers: {
        1: {
            id: 1,
            userId: 1,
            serverId: 1
        },

        2: {
            id: 2,
            userId: 1,
            serverId: 2
        },

        3: {
            id: 3,
            userId: 3,
            serverId: 2
        },

        4: {
            id: 4,
            userId: 2,
            serverId: 2
        },
        5: {
            id: 5,
            userId: 2,
            serverId: 3
        },
        6: {
            id: 6,
            userId: 3,
            serverId: 3
        },
        7: {
            id: 7,
            userId: 3,
            serverId: 1
        }
        }
  },
  ui: {
        loading: false,
        modal: "sign up",
        modal: "sign in"
  },
  session: {

        currentUserId: 1,
  },

  errors: {

        signin: ["Invalid email", "Invalid password"],
        signup: ["Email is already registered", "Invalid password", "Invalid username"]
  }
  
}
```
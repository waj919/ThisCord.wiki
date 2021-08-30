```js 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: “hesterbrown”,
        email: “hesterbrown@aim.com”
      },
      2: {
        id: 3,
        username: “besthacker”,
        email: “besthacker@gmail.com”
      },
      3: {
        id: 3,
        username: “waj919”,
        email: “waj919@gmail.com”
      }
    },
    servers: {
        1: {
        id: 1,
        creator_id: 3,
        name: “Gaming”,
        server_type: “game”
      },
      2: {
        id: 2,
        creator_id: 1,
        name: “Study”
      },
      3: {
        id: 3,
        creator_id: 2,
        name: “Leisure”,
        server_type: “relax”
      }
    },
    channels: {
      1: {
        id: 1,
        server_id: 1,
        name: “league of legends”
      },
      2: {
        id: 2,
        server_id: 1,
        name: “warzone”
      },
      3: {
        id: 3,
        server_id: 2,
        name: “Chemistry”
      },
      4: {
        id: 4,
        server_id: 3,
        name: “Chilling”
      }
    },
    messages: {
      1: {
        id: 1,
        author_id: 3,
        chat_id: 1,
        body: “aram?”
      },
      2: {
        id: 2,
        author_id: 2,
        chat_id: 1,
        body: “down!”
      },
      3: {
        id: 3,
        author_id: 1,
        chat_id: 2,
        body: “who’s down to study?”
      },
      4: {
        id: 4,
        author_id: 2,
        chat_id: 2,
        body: “what do you want to study?”
      },
      5: {
        id: 5,
        author_id: 3,
        chat_id: 3,
        body: “let’s go to the park to relax and have a picnic”
      }
    },
    direct_messages: {
      1: {
        id: 1,
        user_id: 1,
        friend_id: 2,
        body: “you up?”
      },
      2: {
        id: 2,
        user_id: 2,
        friend_id: 1,
        body: “nah bro I’m sleep-texting?”
      }
    },
    friends: {
      1: {
        id: 1,
        user_id: 1,
        friend_id: 2
      },
      2: {
        id: 2,
        user_id: 2,
        friend_id: 1
      }
    }
  }
}

```
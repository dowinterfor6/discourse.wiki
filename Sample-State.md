```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dowinterfor6",
        profile_picture_url: "https://google.com/whatever.png",
        servers: [11, 25]
      },
      2: {
        id: 2,
        username: "someuser",
        profile_picture_url: "https://yahoo.com/whatever.png",
        servers: [11, 25]
      },
      3: {
        id: 3,
        username: "anotherdude",
        message_sent: 1
      }
    },
    servers: {
      11: {
        id: 11,
        name: "Elder Memes Online",
        owner_id: 1,        
        channels: [1,2,3],
      },
      25: {
        id: 25,
        name: "Nova Invicta",
        owner_id: 2,        
        channels: [4,5,6],
        icon_url: "https://facebook.com/lol.png"
      }
    },
    channels: {
      1: {
        name: "general",
        server_id: 11,
      },
      2: {
        name: "trash-talk-101",
        server_id: 11,
        description: "less trash more talk"
      },
      5: {
        name: "general",
        server_id: 25,
      },
    },
    messages: {
      1: {
         message: "time to sleep",
         user: [1,2]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
`
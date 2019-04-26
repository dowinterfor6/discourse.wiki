```js
Logged in:
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dowinterfor6",
        profile_picture_url: "https://google.com"
      }
    },
    servers: {
      1: {
        id: 1,
        name: "Elder Memes Online"
      },
      2: {
        id: 2,
        name: "Nova Invicta"
      }
    },
    messages: {
      1: {
        id: 1,
        message: "dude you suck"
      },
      2: {
        id: 2,
        message: "want to play league tonight?"
      }
    }
  },
  ui {
    homepage: true
  }
}

In a particular discord (server)
{
  entities: {
    users: {
      1: {
        id: 1,
        username: dowinterfor6
      }
    },
    servers: {
      1: {
        id: 1,
        name: "Elder Memes Online"
      },
      2: {
        id: 2,
        name: "Nova Invicta"
      }
    },
    channel: {
      1: {
        id: 1,
        name: "assembly-general"
      },
      2: {
        id: 2,
        name: "generally-not-eso"
      },
      3: {
        id: 3,
        name: "general-memes"
      }
    }
  },
  ui: {
    homepage: false
  },
  errors: {
    channel-name: ["Channel name already exists"]
  }
}
`
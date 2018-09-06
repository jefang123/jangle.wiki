```{
  entities: {
    messages: {
      1: {
        id: 1
        body: "how 2 dance"
        userId: 3
        channelId: 1
      },
      2: {
        id: 2,
        body: "try moving"
        userId: 1
        channelId: 1
      },
      3: {
        id: 3
        body: "or youtube and see what you like"
        userId: 1
        channelId: 1
      }
    },
    servers: {
      1: {
        id: 1
        servername: "Dancers unite!"
        creator_id: 1
        joinedUsers: [1, 3, 4, 24, 90]
        channels: [1, 2, 4, 5]
      },
      4: {
        id: 4
        servername: "Bird Watching Crew"
        creator_id: 3
        joinedUsers: [3, 8, 11, 17]
        channels: [3, 6, 9, 12]
      }
    },
    channels: {
      1: {
        id: 1
        channelname: "General"
        server_id: 1
      },
      2: {
        id: 1 
        channelname: "Off-Topic"
        server_id: 1
      }
    },
    users: {
      1: {
        id: 1,
        username: "dancingRed",
        joinedServers: [1, 55 , 332],
        authoredMessages: [2,3,8]
      },
      3: {
        id: 3,
        username: "SkyHigh",
        joinedServers: [1, 4, 23],
        authoredMessages: [1,4,5]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    messageForm: ["Message body cannot be blank"],
    serverForm: ["Server name cannot be blank"],
    channelForm: ["Channel name cannot be blank"],
    categoryForm: ["Category cannot be blank"]
  },
  session: { currentUserId: 3 }
}```
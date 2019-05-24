```js
{
    entities:{
        users:{
            1: {
                id: 1,
                discord_username: "test1",
                nickname_ID: 1,
                profile_icon_url: "something.png",
                messages_IDs: [1, 4],
                role_IDs: [1, 2],
                friend_IDs: [2],
            },
            2:{
                discord_username: "test2",
                nickname_ID: 2,
                profile_icon_url: "thingamajig.png",
                role_IDs: [1],
            }
        }
        messages:{
            1: {
                id: 1,
                content: "something awful",
                user_ID: 1,
                created_at: sometime object
            },
            2: {
                id: 2,
                content: "that's terrible",
                user_ID: 2,
                created_at: sometime object
            }
            3: {
                id: 3,
                content: "how can I help",
                user_ID: 2,
                created_at: sometime object
            }
            4: {
                id: 4,
                content: "it's joke",
                user_ID: 1,
                created_at: sometime object
            }
        }
        roles:{
            1:{
                id: 1,
                role_name: "joker",
                users_IDs: [1, 2],
            },
            2:{
                id: 2,
                role_name: "terrible person",
                users_IDs: [1],
            }
        }
        servers:{
            1:{
                id: 1,
                server_name: "server"
                channels: [1,2,3],
                general_channel: 1,,
                users: [1,2],
                server_admin: 1,
            }
        }
        channels:{
            2:{
                id: 2,
                channel_name: "channel",
                messages: [1, 2, 3, 4],
            }
        }

    }
    ui: {
        loading: true/false
        }
    errors: {
        login: ["incorrect username/password information"]
    }
    session:{ currentUserID: 1}
}
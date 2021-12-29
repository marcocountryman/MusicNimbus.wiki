```JS
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "therealslimshady@hotmail.com",
                displayName: "Marshall",
                age: 40
              },
            23: {
                id: 23,
                email: "bluecluesrules@nick.com",
                displayName: "steve",
                age: 28
              },
            69: {
                id: 69,
                email: "rocketpower@hotmail.com",
                displayName: "Otto",
                age: 35
              },
        },
        songs: {
            11: {
                id: 11,
                title: "Im Bad",
                artist: "LL Cool J",
                uploaderId: 1
              },
            50: {
                id: 50,
                title: "In Da Club",
                artist: "50 Cent",
                uploaderId: 69
              },
            71: {
               id: 71,
               title: "Dead Presidents II",
               artist: "Jay-Z",
               uploaderId: 69
              }
        },
        comments: {
            1: {
                id: 1,
                content: "Bring back mid 2000s hip hop",
                songId: 50,
                commenterId: 69
              },
            32: {
                id: 32,
                content: "Now this a throw back!",
                songId: 11,
                commenterId: 23
              },
            45: {
                id: 45,
                content: "Jay-Z > Drake"
              },
        }
    },
    ui: {
        loading: false,
        modal: "Signup"
    },
    session: {
        currentUserId: 69,
    },
    errors: {
        login: ["Yo, you put the wrong info dawg."],
        formSubmit: ["This cannot be blank."],
        commentSumbit: ["Comment section must have content."]
    }
}
```
## Frontend Routes

+ `/`
    + If no user logged in: 
        + `Splash Page`
            + `/signup`
                + `SessionForm`
            + `/login`
                + `SessionForm`
    + If user logged in: 
        + `NavBar`
        + `/posts/new`
            + `PostsForm`
        + `PostsIndex`
            + `Likes`
            + `comments/new`
                + `CommentsForm`
        + `Friends(Contacts)`
        + `Shortcuts`
+ `/users/:userId(profile)`
    + `Bio`
        + `BioForm`
    + `PostsIndex`
        + `Likes`
        + `Comments`
        + `CommentsForm`
    + `FriendsIndex`
+ `/search/query+string(users)`
    + `Users`

        
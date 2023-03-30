```javascript
{
    entities:{
        users:{
            1:{
                id:1,
                email: "dummyuser@email.com",
                firstName: 'Dummy',
                lastName: 'User',
                aboutMe: 'Nothing',
                birthday: '1999-01-01',
                gender: 'male'

            }
        }

        posts:{
            1:{
                id:1,
                userId: 1,
                content: 'This is my first test post'
            },
            2:{
                id:2,
                userId:1,
                content: 'This is my second test post!'
            },
            3:{
                id:3,
                userId:4,
                content: "This is another user's post!"
            }
        }

        friends:{
            1:{
                id: 1,
                userId: 1,
                friendId: 2, 
            },
            2:{
                id:2,
                userId: 1,
                friendId: 8,

            },

            3:{
                id:3,
                userId: 1,
                friendId: 4,
            }
        }

        likes:{
            1:{
                id:1,
                userId:1,
                postId:3
            },
            2:{
                id:2,
                userId:2,
                postId:3
            }
        }

        comments:{
            1:{
                id:1,
                userId:1,
                postId:3,
                body: "This is a comment."
            }
            2:{
                id:2,
                userId:2,
                postId:3,
                body: "This is a great comment."
            }
        }
    }

    ui:{
        loading:false,
        modal: true/false
    }

    errors:{
        createUserError: ['That email was already taken'],
        loginError:['Invalid combination of email and password ']
    }

    session:{
        currentUserId: 11
    }
}
```
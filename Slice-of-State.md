```Javascript
{
    entities: {
        user: { 
                1: {
                   id: 1,
                   username: "CCman434",
                   eMail: "ccman4342004@yahoo.com",
                   passwordDigest: "absjdjen#^$aamfb5937",
                   sessionToken: "ndadiuhafoug4ouq34t890",
                   favoriteMovie: "Jurassic Park",
                   favoriteActor: "Tom Cruise",
                   favoriteDirector: "Christopher Nolan",
                   celebrityCrush: "Jessica Alba",
                   createdAt: "2020-02-25",
                   updatedAt: "2020-02-26"
            }
        },

        Actors: {
            1: {
                id: 1,
                userId: 1,
                firstName: "Ben", 
                lastName: "Affleck"
            }
        },

        Castings: {
            1: {
                id: 1,
                ord: 1,
                movieId: 5, 
                actorId: 7
            }
        },

        UserReviews: {
            1: {
                id: 1,
                authorId: 1,
                movieId: 1,
                body: "Another great installment to the Bad Boys franchise",
                rating: 3/5,
                createdAt: "2010-02-24",
                UpdatedAt: "2010-02-25"
            }
        },

        Movies: {
            1: {
                id: 1,
                title: "Starship Troopers",
                synopsis: "An intergallactic battle between earth and planet made up of mutant bugs!",
                director: "Paul Verhoeven",
                rating: 7.2 / 10,
                runtime: "2 hrs 9 mins",
                genre: "Sci-fi",
                releaseDate: "1997-11-07",
                writer: "Edward Neumeier",
                budget: "100M USD",
                boxOffice: "121.2M USD"
            },
        }  
    },

    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        review: ["Review exceeds maximum character length"],
    },
    session: { currentUserId: 1 }
}
```
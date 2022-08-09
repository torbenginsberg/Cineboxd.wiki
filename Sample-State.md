```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'lt_aldo_raine',
        loggedFilms: [1, 4, 9, 12, 16],
        reviewIds: [1, 5, 6],
        listIds: [1, 2, 3],
        likedFilms: [1, 9, 12],
        watchlistFilms: [2, 3, 5],
        ratedFilms: [1, 4, 9, 12, 16]
      },
      2: {
        id: 2,
        username: 'DonCorleone',
        loggedFilms: [2, 3, 8, 13, 17, 18],
        reviewIds: [2, 3, 4],
        listIds: [4, 8, 9],
        likedFilms: [2, 3, 13, 18],
        watchlistFilms: [1, 4, 9, 10],
        ratedFilms: [2, 3, 8, 13, 17]
      },
      3: {
        id: 3,
        username: 'JackSparrow',
        loggedFilms: [5, 7],
        reviewIds: [],
        listIds: [10],
        likedFilms: [5],
        watchlistFilms: [1, 4, 9, 10, 11, 12, 13, 14],
        ratedFilms: [5]
      }
    }
    films: {
      5: {
        id: 5,
        title: 'Inglorious Basterds',
        year: 2009,
        length: '153 mins',
        directorId: 2,
        actorId: 1,
        summary: 'In Nazi-occupied France during WWII, a group of Jewish-American soldiers known as "The Basterds" are chosen specifically to spread fear throughout the Third Reich by scalping and brutally killing Nazis. The Basterds, led by Lt. Aldo Raine, soon cross paths with a French-Jewish woman who runs a movie theater in Paris which is targeted by the soldiers.',
        genre: 'Thriller',
        avgRating: 4.3
      },
      7: {
        id: 7,
        title: 'The Godfather',
        year: 1972,
        length: '175 mins',
        directorId: 3,
        actorId: 4,
        summary: 'Spanning the years 1945 to 1955, a chronicle of the fictional Italian-American Corleone crime family. When organized crime family patriarch, Vito Corleone, barely survives an attempt on his life, his youngest son, Michael, steps in to take care of the would-be killers, launching a campaign of bloody revenge.',
        genre: 'Drama',
        avgRating: 4.5
      }
    }
    reviews: {
      2: {
        id: 2,
        filmId: 5,
        authorId: 1,
        rating: 5.0,
        body: 'this is the greatest movie on planet earth.',
        like: true,
        rewatch: true,
        contains_spoilers: false
      }
    },
    lists: {
      2: {
        id: 2,
        title: 'Movies I've Seen 10+ Times',
        description: 'The films that I can revisit over and over again',
        listFilmIds: [5, 7]
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Oops! Try again"],
    reviewForm: ["Review body cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```
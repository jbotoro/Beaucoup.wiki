{ 
  entities: {
    users: {
      5: {
        id: 5,
        name: "Jordan Black",
        email:  "jblackthrowaway@yahoo.com",
      },
      6: {
        id: 6,
        name: "Todoroki",
        email:  "halfhothalfcold@hotmail.com",
      },
      7: {
        id: 7,
        name: "Saitama",
        email: "heroforfun@nasa.org,
     }
    },
    movies: {
      1: {
        id: 1,
        title: "Akira,
        year: 1988,
        rating: 8,
        description: "Neotokyo",
        video_url: "www.animé.com/Akira"
        category_ids: [1]
      },
    },
    shows: {
      12: {
        id: 12,
        title: "One Punch Man",
        year: 2015,
        rating: 10,
        description: "Saitama saves the world",
        video_url: "www.animé.com/OnePunchMan"
        season_ids: [1,2]
        category_ids: [3,4,5]
      },
    },
    seasons: {
      10: {
        id: 10,
        number: 3,
        episode_ids: [1,2,3,4,5,7,8]
      }
    },
  episodes: {
      1: {
        id: 1,
        title: "The Strongest Man",
        number: 1,
        description: "Saitama dreams of a challenge",
        video_url: "www.animé.com/OnePunchMan/season1/episode1",
        season_id: 1,
        show_id: 12,
      }
    },
 categories: {
      2: {
        id: 2
        name: "Action",
        show_ids: [12],
        movie_ids: [1],
     }
   }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 3 }
}
~~~~
{
  entities: {

    user: {
      id: 456,
      profile: 'prison mike',
      listedShowIds: [1,5,7]
    }
    shows: {
      1: {
        id: 1,
        title: 'bojack horseman',
        year: 2011,
        maturityRating: 'TV_MA',
        description: 'Bojack Horseman, a washed up movie star, navigates life as an alcoholic talking horse',
        title_card_url: 'imageurlhere.png',
        video_url: 'videourlhere.mov',
        actor_ids: [1,3],
        genre_ids: [1,2],
      }
      2: {
        id: 2,
        title: 'stranger things',
        year: 2015,
        maturityRating: 'TV_14',
        description: 'Children do things they should really leave to the adults, also everyone hates that barb died even though she sucked',
        title_card_url: 'imageurlhere.png',
        video_url: 'videourlhere.mov',
        actor_ids: [2],
        genre_ids: [1,3]
      }

    }

    genres: {
      1: {
        id: 1,
        name: 'NewtFlix Originals',
        show_ids: [1,2]
      }
      2: {
        id: 2,
        name: 'Shows about lovable but deeply flawed anthropomorphic animals',
        show_ids: [2]
      }
      3: {
        id: 3,
        name: 'kids shows (as in shows about kids, not made for kids)',
        show_ids: [3]
      }
  }


  }

  session: {
    id: 456,
  }
}

~~~~
## Bonus
~~~~
{
  actors: {
    1: {
      id: 1,
      name: 'That one guy from Breaking Bad',
      shows: [1]
    }
    2: {
      id: 2,
      name: 'Patton Oswalt',
      shows: [1]
    }
    3: {
      id: 3,
      name: 'Todd',
      shows: [1]
    }

  episodes: {
    id: 13,
    title: 'the vanishing of will byers'
    episodeNum: 1
    description: 'Will byers' friends and family begin the search for the missing as strange things begin to happen in their small town'
    showId: 2
  }
}
~~~~
### episodes
* add episodeIds array to shows objects
* add currentEpisodeid to user myList
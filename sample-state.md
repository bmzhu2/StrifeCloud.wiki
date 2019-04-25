```js
{
  entities: {
    users: {
      5: {
        id: 5,
        username: "tifa_lockhart",
        authoredCommentIds: [1]
      },
      12: {
        id: 12,
        username: "celes",
        authoredCommentIds: [1]
      }
    },
    songs: {
      27: {
        id: 27,
        title: "Those Who Fight Further",
        uploaderId: 5
      },
      44: {
        id: 44,
        title: "Celes's Theme",
        uploaderId: 12
      },
      45: {
        id: 45,
        title: "Aria di Mezzo Carattere",
        uploaderId: 12
      }
    },
    comments: {
      77: {
        songId: 45,
        userId: 5,
        body: "This is amazing!"
      },
      79: {
        songId: 44,
        userId: 5,
        body: "I'm definitely going to play this song at the bar tonight. It's so smooth and mellow."
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["This email is already in use"]
  },
  session: { 
    currentUserId: 12,
    currentSongId: 44
  }
}
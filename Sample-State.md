``` {
  entities: {
    photos: {
      1: {
        id: 1,
        imageUrl: /assets/photo1.svg,
        userId: 5,
        albumId: 2
      },
      2: {
        id: 2,
        imageUrl: /assets/photo2.svg,
        userId: 9,
        albumId: 3
      },
      3: {
        id: 3,
        imageUrl: /assets/photo1.svg,
        userId: 11,
        albumId: 1
      }
    },
    users: {
      5: {
        id: 5,
        username: "starving_artist",
        pictures: [1, 4, 5],
        albums: [1, 2]        
      },
      9: {
        id: 9,
        username: "mister_photo",
        picturesId: [2],
        albums: [1, 2, 3] 
      }
    },
    comments: {
      5: {
        photoId: 3,
        body: "I like this photo",
      },
      9: {
        photoId: 3
        body: "I don't like this photo"
      },
      11: {
        photoId: 2
        body: "I think you need a better camera"
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 11 }
}```
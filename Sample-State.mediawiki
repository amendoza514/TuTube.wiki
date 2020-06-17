{
  entities: {
    users: {
      1: {
        id: 1,
        username: "red_macaw",
        uploadedVideoIds: [1, 3],
        likedIds: [1],    
        commentIds: [1, 2],  
        subscribedIds: [1, 2, 3]     
      },
      2: {
        id: 1,
        username: "orange_macaw",
        uploadedVideoIds: [2, 4],
        likedIds: [2],    
        commentIds: [3, 4],  
        subscribedIds: [4, 5]     
      }
    },
  },
 videos: {
      1: {
        id: 1,
        title: "yellowbirds like yellow-berries",
        uploaderId: 11,
        likerIds: [11,25],
        commenterIds: [11,25]
      },
      2: {
        id: 2,
        title: "orange-birds also like pink potatoes",
        uploaderId: 25,
        likerIds: [],
        commenterIds: [5, 7],
      },
    },
 comments: {
      1: {
        id: 1,
        authorId: 2,
        videoId: 2,
        content: "This is bad. This is real bad.",
      },
      2: {
        id: 2,
        authorId: 3,
        songId: 4,
        body: "Excellent craftsmanship, beautiful wood staining",
      },
   },

  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination, try again"],
    comments: ["Comments cannot be blank"],
    videoTitle: ["Video tile cannot be blank"],
  },
  session: { currentUserId: 25 }
}
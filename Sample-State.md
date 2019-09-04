```js

{
  entities: {
    comments: {
      1: {
        id: 1,
        observerId: 2,
        observationId: 2
        body: "cool observation!"
      }
    },
    identifications: {
      1: {
        id: 1,
        observationId: 1,
        observerId: 2,
        guess: "Life",
      },
      2: {
        id: 2,
        observationId: 2,
        observerId: 1,
        guess: "Canis Lupus",
      },
      3: {
        id: 3,
        observationId: 3,
        observerId: 2,
        guess: "Orcinus orca",
      },
      4: {
        id: 4,
        observationId: 4,
        observerId: 2,
        guess: "Geospiza",
      },
    }
    observations: {
      1: {
        id: 1,
        observerId: 2,
        identificationId: [1],
        commentId: [],
        photoId: [1],
      },
      2: {
        id: 2,
        observerId: 1,
        identificationId: [2, 5],
        commentId: [1],
        photoId: [2, 3],
      },
      3: {
        id: 3,
        observerId: 1,
        identificationId: [3],
        commentId: [],
        photoId: [4, 5],
      }
      4: {
        id: 3,
        observerId: 1,
        identificationId: [4],
        commentId: [],
        photoId: [6],
      }
    },
    users: {
      1: {
        id: 1,
        username: "CharlesDarwin",
        description: " A naturalist, geologist and biologist",
        observationIds: [2, 3, 4],
        photoIds: [2, 3, 4, 5, 6],
        identificationId: [2, 3, 4],
      },
      2: {
        id: 2,
        username: "MajesticCorgi",
        description: "A good boi"
        observationIds: [1],
        identificationId: [1, 5],
        photoIds: [1],
      },
    },
    photos: {
      1: {
        id: 1,
        photo: photo1.jpeg,
        observationId: 1,
        observerId: 2,
      },
      2: {
        id: 2,
        photo: photo2.jpeg,
        observationId: 2,
        observerId: 2,
      }
      3: {
        id: 3,
        photo: photo3.jpeg,
        observationId: 2,
        observerId: 2,
      }
      4: {
        id: 4,
        photo: photo4.jpeg,
        observationId: 3,
        observerId: 2,
      }
      5: {
        id: 5,
        photo: photo5.jpeg,
        observationId: 3,
        observerId: 2,
      6: {
        id: 6,
        photo: photo6.jpeg,
        observationId: 4,
        observerId: 2,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["incorrect username/password combination"],
    observationForm: ["Observation must have a taxa"],
  },
  session: { currentUserId: 2 }
}

```
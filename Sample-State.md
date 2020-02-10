```{
  entities: {
    users: {
      1: {
        id: 1,
        email: ''
      }
    },
    spots: {
      1: {
        id: 1,
        name: '',
        longitude:
        latitude:
        address: '',
        description: '' (text)
      }
    },
    bookings {
      1: {
        id: 1,
        start_date: (date),
        end_date: (date),
        user_id: 1,
        spot_id: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        user_id: 1,
        spot_id: 1,
        body: '' (text)
      }
    }
  }
  ui: {
  },
  errors: {
    login: ['Incorrect username or password.'],
    signup: [],
    booking: [],
    review: []
  },
  session: { currentUserId: 1 }
}
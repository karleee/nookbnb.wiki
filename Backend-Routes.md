# Backend Routes
## HTML

| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/`       | `StaticPagesController#root`      |

## API Endpoints
### `users`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/api/users`       | returns user information      |
| `POST`                      | `/api/users`       | user sign up      |

### `session`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `POST`                      | `/api/session`       | user log in     |
| `DELETE`                      | `/api/session`       | user log out     |

### `spots`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/api/spots`       | returns spot information     |
| `GET`                      | `/api/spots/:id`       | returns a spot     |

### `bookings`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `POST`                      | `/api/bookings`       | creating new booking    |
| `GET`                      | `/api/bookings/:spot_id`       | returns bookings for a spot     |
| `GET`                      | `/api/users/:user_id/bookings`       | returns bookings for a user     |

### `reviews`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `POST`                      | `/api/reviews`       | creates a review    |
| `DELETE`                      | `/api/reviews/:id`       | delete a review     |
| `GET`                      | `/api/spots/:spot_id/reviews`       | returns reviews for a spot     |
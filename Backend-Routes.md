## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### User

+ `POST api/users` - Create a new user
+ `GET api/users/:id` - Fetch info on single user

### Session

+ `POST api/session` - Login
+ `DELETE api/session` - Logout

### Items

+ `POST api/users/:user_id/items` - Create a new item nested under users
+ `GET api/users/:user_id/items` - Fetch list of items associated with user
+ `GET api/items/:id` - Fetch info on single item
+ `PATCH api/items/:id` - Upadate an item
# Friend Request Schema

Friend requests are stored separately from user data, in their own collection. The friend request schema includes the following fields:

- `sender`: The ID of the user who sent the friend request. This is a string field.
- `receiver`: The ID of the user to whom the request was sent. This is a string field.
- `status`: The current status of the friend request

. This is a string field and can be one of the following values: "pending", "accepted", or "rejected".
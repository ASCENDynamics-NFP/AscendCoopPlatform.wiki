# Request Schema

Requests are stored separately from other data, in their own collection. The request schema includes the following fields:

- `id`: A unique identifier for the request.
- `sender`: The ID of the user who sent the request. This is a string field.
- `receiver`: The ID of the user or group the request is directed to. This could be a user ID for friend requests or a group ID for group-join requests.
- `type`: The type of request. This is a string field and could be 'friend' for friend requests or 'group-join' for group-join requests.
- `status`: The current status of the request. This is a string field and can be one of the following values: "pending", "accepted", or "rejected".

```javascript
{
  'id': 'request-id',
  'sender': 'user-id',  // The user who initiated the request
  'receiver': 'user-id or group-id', // The user or group the request is directed to
  'type': 'friend' or 'group-join',  // The type of request
  'status': 'pending', 'accepted', 'rejected'  // The status of the request
}
```

This kind of design can reduce redundancy and improve the consistency of your application. When you choose to abstract the schemas like this, you might have to include conditional logic in your application code to handle different types of requests appropriately.
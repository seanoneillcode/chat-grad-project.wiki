# Users

`GET /users`
* Gets the list of users as a JSON array.
* Example response body: `[{ id: 'bob', name: 'Bobby McBobberson'}, ...]`

# Conversations

`GET /conversations`
* Gets the list of conversations for the authenticated user as a JSON array.
* Example response body: `[{ user: 'bob', lastMessage: 123454656, anyUnseen: true }, ...]`

`POST /conversations/bob`
* Sends a message to the user `bob`.
* Body is a JSON object containing:
  * A `sent` field that is the unix timestamp of when the message was sent.
  * A `body` field containing a string of the message to be sent.
* Example request body: `{ sent: 123445, body: 'Hello!' }`

`GET /conversations/bob`
* Gets the messages in conversation with `bob`. This includes both the messages sent by `bob` and to `bob`.
* Returns 404 if there is no existing conversation with `bob`.
* Example response body: `[{ sent: 123456, body: 'Hello!', seen: true, from: 'bob' }, ...]`

GET /conversations/stag-do
	get messages from stag do group conversation
	[{ sent: 123456, body: 'Hello!', seen: true, from: 'bob' }, ...]


// Groups

POST /groups
	create group
	{ id: 'stag-do', title: '#yolo' }

GET /groups
	get groups I am in
	[{ id: 'stag-do', title: '#yolo' }, ...]

GET /groups/stag-do
	get details of group (title?)
	{ id: 'stag-do', title: '#yolo' }

PUT /groups/stag-do
	update details of group
	{ title: '#yolo' }

DELETE /groups/stag-do
	remove group

// Group users

POST /groups/stag-do/users
	add bob to group
	{ user: 'bob' }

GET /groups/stag-do/users
	get users in group
	['bob', ...]

DELETE /groups/stag-do/users/bob
	remove bob from group

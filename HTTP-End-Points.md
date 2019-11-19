```
GET http://localhost:3000/api/lobbies/:lobby_id/queued_videos/new_videos/:latest_seqno - returns videos after the seqno

POST http://localhost:3000/api/login
{
	"name": "test2",
	"password": "test2"
}

POST http://localhost:3000/api/signup
{
	"user": {
		"name": "test3",
		"password": "test3"
	}
}

GET http://localhost:3000/api/lobbies/:lobby_id/lobby_messages/new_messages/:latest_seqno - returns new messages

POST http://localhost:3000/api/lobbies/:lobby_id/lobby_messages/
{
	"lobby_message": {
		"message": "hello world!"
	}
}

GET http://localhost:3000/api/lobbies - lists the lobby feed

POST http://localhost:3000/api/lobbies
{
	"title": "a video url :P",
	"desc": "test",
	"currentVideoId": "test"
}
```
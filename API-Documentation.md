# Luma Shorts Feed API

So, you want to create a client for Luma Shorts right? Great! The V1 API for the feed is found at [https://lumaprojects.github.io/shorts/feed.json](https://lumaprojects.github.io/shorts/feed.json)

An example of the feed output is
`{
  "id": 1,
  "title": "Example Short",
  "videoUrl": "https://lumaprojects.github.io/shorts/shorts/mp4/example.mp4",
  "uploader": "Example Channel",
  "username": "examplechannel",
  "avatarUrl": "https://lumaprojects.github.io/shorts/images/profile.jpg",
  "thumbUrl": "https://lumaprojects.github.io/shorts/thumbs/example.jpg"
 }
`
Each object represents a single short.

`"id"` is used to identify a specific short. Clients can use this for tracking which short is currently being watched. For example `"id": 1`.

`"title"` is a string used to show the title of the video like "Example Short".

`"videoUrl"` is the link where the video file (MP4) is stored. Clients should use this to load a short in a video player.

`"uploader"` is the Display Name for the person who uploaded the short. Example `"uploader": "Owen Tech Gaming"`

`"username"` is the internal field to tell who uploaded it. It can be used for a profile function if you do `https://lumaprojects.github.io/shorts/profiles/USERNAMEHERE.json`. A example link is `https://lumaprojects.github.io/shorts/profiles/owentechgaming.json`. An example from the JSON is `"username": "owentechgaming"`

`"avatarUrl"` is a link to the profile picture of the uploader. Clients can display this next to the username.

`"thumbUrl"` is the link to the thumbnail of the short. It can be used for a profile function in the client you make. What it can be used for is 
* Video Cards
* Feed Previews
* Profile Pages
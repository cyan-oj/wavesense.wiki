# Technologies & Technical Challenges

WaveSense will be build on the MERN stack  (MongoDB, Express, React, and Node)

We will be leveraging the youtube api as out source of audio content. 

The visualizer will be built using Threejs.

## Backend: MongoDB/Express

User preferences and playlists will be stored in a noSQL database.

### Models:
Users: stores basic auth information for the user and allows them to save their preferences for later use or use on other devices

Playlists: playlists each belong to one user and consist of links to the audio source

## Frontend: React/Node.js

Visualizer: Threejs will provide the visual context for the visualizer, using data provided by the Web Audio api.

UI: we don't want to interupt the listening experience, so all user-interaction should take place on the same page. We will be using React to allow the user to sign in and out and manipulate their palylists without leaving the playlist page. Once they're set up, the user should be able to get the UI out of the way and just enjoy the visualiser.

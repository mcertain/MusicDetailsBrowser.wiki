This Git Repository contains a sample project that I have coded to demonstrate some of my iOS skills using Swift for technical interview purposes only.

This app displays a playlist that it downloads using JSON based REST endpoints. When the user clicks on an item in the playlist then the app can gather other details about songs in the playlist and then store that information in a custom LRUCache that is available both off and online.  The app is only meant to showcase different iOS design concepts in Swift to spark conversation during technical interviews regarding my experience.

The app should work in the iOS simulator, but if you want to click on the link button to play a song from the details view, then you will need to do that from an iOS device with an active Spotify or Apple Music account.

While using the Music Details Browser app, you can toggle Wifi off/on to see how the app reacts when the network becomes unavailable.  You should see that anything already cached is available, otherwise it will indicate it’s unavailable since the network is down.  There should be 6 items displayed by default but the cache is configured to only have 5 slots. So you’ll see that if the network is unavailable even if you’ve viewed all items previously then the oldest item viewed should be unavailable because it’s no longer cached.

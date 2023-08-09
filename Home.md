Welcome to the GeoCaching wiki!

## Introduction

### What is Geocaching

Geocaching is a real-world outdoor treasure hunting game where participants use GPS-enabled devices to navigate to specific coordinates and find hidden containers called geocaches. 

### What is GeoCache
The term "geocache" refers to the container or cache itself, which can vary in size and appearance, from small magnetic containers to larger boxes or even ammo cans. Geocaches are typically hidden in various locations around the world, including parks, forests, urban areas, and scenic spots. The coordinates of these geocaches are shared online on geocaching platforms or websites. 

### GeoCaching in real life
Geocaching offers an enjoyable outdoor activity that combines elements of navigation, exploration, puzzle-solving, and community engagement. It can be enjoyed by individuals or groups of all ages as a way to discover new places while challenging themselves mentally and physically. People use geocaching to search and find geocaches.  Folks use their GPS receivers or smartphones with dedicated geocaching apps to input the coordinates and guide them towards the geocache's location. Once they reach the general vicinity of the cache, they rely on clues provided by previous finders or hints within the app to search for it. 
 

## Geocaching application with ArcGIS Maps SDK

### User workflow of the Geocaching Application - Phase 1 

- Create a map with various built in geocaches around the Redlands area. (Map has static data)
- Create a feature service consuming the above map and load the feature service in the app.
- Get the current location of the user using the app and display the location on the map.
- When the user selects a particular geocache, display the information of that geocache.
- Click on the Navigate button, which will draw a line from your location to the selected geocache object, and point you to the direction of the object. 
- Has the ability to Pause/Resume/Stop the navigation.
- Once reached, the navigation stops, and you'd be able to add notes to the geocache object (found on xxx date, edit the description etc)

### Advanced User workflow of the Geocaching Application - Phase 2

- Allow user to add geocaches to the map and save its location.
- Add information about the geocaches, description, when it was added.
- add attachments - add image/selfie of the person/object

## Tasks
- Create a map with various built in geocaches around the Redlands area. (Map has static data)
- Create a feature service consuming the above map
- Create the geocache app using arcgis maps sdk for kotlin
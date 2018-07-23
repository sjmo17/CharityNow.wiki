# CharityNow
An app for users to search for local charities to donate to.
​
## Audience
This app is for anyone who has extra food or items that they wish to get rid of or donate by letting them search for local charities and organizations.

Users can search for local organizations and charities around them when they wish to donate something. Filters can narrow down their searches, such as distance, location, items the group needs, organization, etc. The app will incorporate location services and map data to calculate which charities are closest and in the area. Clicking on the organization will also give people information about the organization and statistics. Future features may include a news feed which supplies information on groups/organizations or bookmarked ones, and statistics/information on poverty and environmental issues(pollution, recycling, human interference with the environment).
​
## Experience
A user opens the app and is greeted with a map of their current location. They can then search for local charities using keywords and filters. Pins will appear on the map, displaying charities according to filters and display basic information like organization name and address. The user can then click for more information, including a website link, image of the location, and description.
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
Pins/Search Locations Model
​
## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
Main Map View
Search Popup View
Location/Pin Information View
​
## Controllers
[What controllers will we need? What will they do?]
Main Map Controller - shows map view to user, shows visible pins on locations, preview information on pins
Search Controller - holds information from filters & search
Information Controller - displays information about location/charity
​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
Model Service that creates models based on search results gotten from API
​
# Weekly Milestone
## Week 4 - Usable Build
* Paper prototype
* Planning UI and Framework
* Main Views and Flow
​
## Week 5 - Finish Features
* Search function
* Organizations based on locations
* Search filters
* Organization Information when clicking for more information
* Pins on map around user location
* Basic information displayed on pin when clicked

## Week 6 - Polish
* Color, better interface, aesthetic, app icon
* News feed
* Bookmarked groups for news feed
* Bookmarked groups appear on map originally(different color pins)
* Environment Statistics
* Reset search to bookmarked locations

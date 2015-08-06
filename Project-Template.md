#Project Template

We've got a set of files in the project repository that will help with structure, development, and testing. Good development practice means keeping HTML, CSS, and JS all in their own separate files, so that's what this starter template does.

###index.html
This file includes the stylesheets and JS files in the <head> section, and provides four <div> areas for output and display: a messages area, a controls area, the map area, and a debug area. It also calls the starter / initialize routine upon load.

###css files
The css file we'll be handing over to the group is maps.css, which will have all the styles needed for showing the map and all the messages and controls associated with the map. The testWrapper.css file has css to support anything else, which is anything not in the map's domain but still needed for the testing shell and page.

###testWrapper.js
This simulates the other group's code calling our map code. It has a set of test data that is passes to out map routines. This is used as a testing shell, and when we have everything working, it'll demonstrate for the group how to call our map routines.

###helperMap.js
This is our baby. It will contain all of the map code. Note that our code doesn't generate locations or grab Twitter data -- that'll be handled by the other teams in the project and simulated by our testWrapper. Our code receives the marker data, draws the maps and markers, and supports any buttons or controls we want to have operational with the map.



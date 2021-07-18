# OBS (Open Broadcaster Software) Guide

This works with the online version or a downloaded version.

1. In [OBS](https://obsproject.com/) (or similar), create a browser source.
2. If you wish to use the online version set the URL to [https://aerilym.github.io/SWRPG-Destiny-Point-Tracker/](https://aerilym.github.io/SWRPG-Destiny-Point-Tracker/) otherwise set the source as the index.html file in your downloaded version. (by ticking local file and finding it)
3. Set the width and height to any you prefer, I suggest you make the width the same width and height to the size of the canvas (eg. 1920x1080). I recommend setting up the tracker and number of tokens with full screen, then adjusting the cropping and size of the browser source.
4. If it isn't already there, add the following to the Custom CSS section: `body { background-color: rgba(0, 0, 0, 0); margin: 0px auto; overflow: hidden; }` Then press ok
5. Right click the browser source and click "interact", this will allow you to interact with the tool and set it up for use.
6. Add the amount of destiny points you will use, flipping the default dark point to light. Then press "reset used" on the app, to reset the used points counter (if applicable)
7. You can now click the eye icon on the app, this will hide all the buttons and information and make only the app visible.
8. You should keep this "interact" window open so you can flip the destiny points between light and dark during the game (this can be done by clicking on the point you wish to flip)

    NOTE: If you change any variables of the browser source (in the "properties" menu) the source with refresh and you will lose any changes you have made to the app.

    NOTE: There are options available to move the "eye" button to other parts of the page, this is useful if you wish to place the eye somewhere it won't be seen on OBS (like off the screen/canvas).
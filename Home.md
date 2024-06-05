Preface:

Unfortunately the setup guide is not very detailed and the experience is not as nice as I would like currently. I'm working on improving this so watch out for updates.

Setup guide:

- Download the .yymps
- Add the demo folder if you are testing PolyGm in a blank project or want to use the demo sprites
- Open the script titled PolyGmGlobals
  - Read through it
  - Edit the mandatory global variables
- It's up to you to work out how you will instantiate the two mandatory objects (PolyGmCamera and PolyGmEditor).
  - Determine what part of the game you want the polygon editor to appear in (for example, if your game only has two rooms (rm_menu and rm_game) you would probably want the level editor to appear in rm_game).
  - Then decide how you will create the two objects. One way would be to have a button press deactivate any existing camera or visual effects and create the two objects.
- Finally, it's up to you to implement saving
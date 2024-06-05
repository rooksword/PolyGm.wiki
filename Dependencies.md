PolyGm relies on two small scripts which you may already have an alternative for.

First, there is BasicButtons. This is a simple script which sets up some buttons for the UI. If you have a different UI system which does not conflict with BasicButtons and you would prefer to use, you will have to do some work to replace BasicButtons.

Second, there is Vec2. This script initializes a Vec2 struct with some basic functions. Since you may already have functionality to handle 2d vectors you will have to modify PolyGm to use that system as well (but only if there is a conflict that you are worried about).
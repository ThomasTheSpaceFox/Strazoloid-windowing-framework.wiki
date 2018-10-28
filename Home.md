## Welcome to the Strazoloid wiki!
Strazoloid is a multi-windowing framework for pygame.  No, it doesn't magically let you use multiple pygame windows. What it does let you do is create multi-window UIs in a pygame window. 

For less confusion, each sub-window if you will, is called a "frame".  and a main "desktop" object offers the same level of control for the backdrop, so things like task bars and whatnot are quite doable.
  
See [[Strazoloid in Action|Strazoloid-in-action]] for a list of pygame apps that are known to use Strazoloid
### Features:
*  its single-function-call-based API is perfect for class instances & threading
*  easy to manage status flag system makes it easy to catch what events you need, and ignore what you don't.
*  Its simple API and ready-made design means you can get a basic GUI up and running quickly.
*  Handles the details of running multi-window UIs in pygame, so you can spend more time making your game fun, or your application useful.
*  Provides background tasks in the form of 'ghost' tasks. These follow the same function-call-based API as frames and the desktop. They also get all mouse click and keyboard events. Useful for things that require being in sync with the rest of the application.
*  The desktop class uses the same API as the frames, with only minor differences.


# Libraries

As stated in the project description, it uses SDL for its 2D graphic system, in conjunction with SDL_image, SDL_ttf, SDL_mixer and SDL_gfx for other needs (the transition to SDL2 and friends is in progress). The original GunBound software also uses some 3D in the backgrounds while playing, but at the moment this functionality is not planned in LinBound - at least, not with real 3D.  
The network abilities will be implemented with SDL-net.

The GUI subsystem may use SDL-widgets or guisan.

Physics (collision, gravity) will use Box2D, terrain damage will be implemented directly.

To read and use maps drawn by users, description files will be required. XML language parsed with tinyXML2 is my current choice. Furthermore, this will allow the use of WarMUX maps at least for testing, as the game shares many features with Worms and, of course, WarMUX. Although this open-source project died in late 2011, it could provide some interesting insights, just like the similar and still living Hedgewars.  
XML will also be used for avatar item lists. 
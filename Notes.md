# Notes
Notes to myself about anything that needs to be explained or remembered.

**Animation.cpp** - I thought about using and returning vector of `shared_ptr` in order to have more safe memory management, but I decided against it, because I am storing `SDL_Texture*` which needs to be deleted with `SDL_DestroyTexture()`, I did not found information, if it only frees memory or also does something more, that is why I will use normal pointers, because `shared_ptr` frees its memory automatically and not with `SDL_DestroyTexture()`.

**InteractableComponent.cpp** - Instead of `IsLeftClickPressed` I used `IsLeftClickDown` to check for interaction. My mistake was that between times when mouse button is pressed and released multiple frames can pass, thus if something (Like SignInteractable) tries to do some action when button is pressed, it happens multiple times. Commit - e3f3ff0be282412b5e41f6b8d023ad341bcbe3c4

**First memory leak I have encountered**:
Fix - 46e04787ff96152987f2c8e87758244e4b2fc3d5. To be honest, I naively believed I can avoid those, at least in this project, because of small scale of the game, however, I was wrong. I could swear I saw practices where people reuse surfaces for textures, if I understand correctly even [ttf documentation hints about it](https://www.libsdl.org/projects/docs/SDL_ttf/SDL_ttf.html#:~:text=3.4.1-,TTF_RenderText_Solid,-SDL_Surface%20*TTF_RenderText_Solid(TTF_Font). So what happened was, when rendering text on screen I would create a pointer for surface, then reuse it for textures, I would set it to the result of `TTF_RenderText_Solid()`, after that I would free it once after all the rendering was done. But that was not the case, from my understanding `TTF_RenderText_Solid()` returns completely new surface everytime and I need to free it right after I use it.

Just random thoughts:
Interactable system and loading interactables into the scene could be better. Right now it is messy, because you have to separately provide image type in the level file. I think I tried and over optimized it or optimized it in a bad way. Probably scene should not handle everything?

I think it would have been a better idea to put public variables at the top of the header file for classes. Usually you do not really care about private variables when you want to use a class, you want to know what it can do and that means public variables.

Pick naming and casing conventions and stick to them!!!!

For levels, if I know how many enemies or obstacles I will have, or just in general try to create as many things as possible on the stack to avoid memory fragmentation. Cherno had really nice explanation https://www.youtube.com/watch?v=eNSkYAzC_ew

Closing notes:
I'm glad I managed to 'finish' this game. It was not my actual goal in the beginning, because all I wanted to do was to create enough so I could understand c++ better. I decided to finish it with all 4 levels and music etc. just because I thought it would be nice to finish a project 'properly'. Obviously, I could have developed it further, refactored and made it a lot better with nicer looking code, considering everything I have learned since I started, but I think its enough. Now, I can move on to create new and better projects with all the experience I have gained. I know that my next c++ project will be better than this one thanks to it and I hope I will be able to keep the trend going.

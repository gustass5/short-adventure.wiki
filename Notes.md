# Notes
Notes to myself about anything that needs to be explained or remembered.

**Animation.cpp** - I thought about using and returning vector of `shared_ptr` in order to have more safe memory management, but I decided against it, because I am storing `SDL_Texture*` which needs to be deleted with `SDL_DestroyTexture()`, I did not found information, if it only frees memory or also does something more, that is why I will use normal pointers, because `shared_ptr` frees its memory automatically and not with `SDL_DestroyTexture()`.

**InteractableComponent.cpp** - Instead of `IsLeftClickPressed` I used `IsLeftClickDown` to check for interaction. My mistake was that between times when mouse button is pressed and released multiple frames can pass, thus if something (Like SignInteractable) tries to do some action when button is pressed, it happens multiple times. Commit - e3f3ff0be282412b5e41f6b8d023ad341bcbe3c4
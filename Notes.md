# Notes
Notes to myself about anything that needs to be explained or remembered.

**Animation.cpp** - I thought about using and returning vector of `shared_ptr` in order to have more safe memory management, but I decided against it, because I am storing `SDL_Texture*` which needs to be deleted with `SDL_DestroyTexture()`, I did not found information, if it only frees memory or also does something more, that is why I will use normal pointers, because `shared_ptr` frees its memory automatically and not with `SDL_DestroyTexture()`.
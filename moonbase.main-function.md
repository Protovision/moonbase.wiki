After the engine loads config.lua and main.lua. The engine will will execute _moonbase.main_ function within a new coroutine. 

That coroutine may call _moonbase.yield( )_ any time, which will suspend the coroutine's execution and allow the engine to resume it's frame loop of reading user input, calling moonbase.event callbacks, and rendering the window's graphics. 

The coroutine started from _moonbase.main_ may resume execution from where it left off if _moonbase.resume_ is called from within any of the moonbase.event callbacks.
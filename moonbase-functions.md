##### moonbase.getFps( )
Returns the number of frames per second that the engine is executing. The engine's fps is not necessarily the same as the window's refresh rate. 

##### moonbase.resume( )
Resumes execution of the game coroutine, suspending the engine's execution until moonbase.yield( ) is called.

##### moonbase.setFps( fps )
Sets the number of frames per second that the engine executes. The engine's fps is not necessarily the same as the window's refresh rate.

##### moonbase.yield( )
Resumes the engine's execution, suspending the game coroutine until moonbase.resume( ) is called from within one of the moonbase.event callbacks.

##### moonbase.quit( )
Triggers moonbase.event.shutdown( ) to be called, before shutting down and exiting the engine.


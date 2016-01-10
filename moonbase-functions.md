##### moonbase.getFps( )
Returns the number of frames per second that the engine is executing. The engine's fps is not necessarily the same as the window's refresh rate. 

##### moonbase.getTicks( )
Returns the number of milliseconds since the engine began initialization.

##### moonbase.resume( ... )
Resumes execution of the game coroutine, suspending the engine's execution until moonbase.yield( ) is called. Arguments passed to this function will be returned from the last call to _moonbase.yield_

##### moonbase.setFps( fps )
Sets the number of frames per second that the engine executes. The engine's fps is not necessarily the same as the window's refresh rate.

##### moonbase.yield( )
Resumes the engine's execution, suspending the game coroutine until moonbase.resume( ) is called from within one of the moonbase.event callbacks. When this coroutine resumes, moonbase.yield returns any arguments that were passed to moonbase.resume

##### moonbase.quit( )
Triggers moonbase.event.shutdown( ) to be called, before shutting down and exiting the engine.


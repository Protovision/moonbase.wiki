moonbase executes zip files that contain lua scripts. moonbase exports lua functions, allowing you to: render images, render text, play sounds, and detect mouse and keyboard events.

As of now the following platforms are supported: Linux, Mac

#### Quick start in 10 easy steps
1. Download source

2. Extract

3. Go into directory

4. Run make command

5. Go to build/ folder

6. Create a file named main.lua

7. Edit main.lua to contain:
```
moonbase.video.setDrawColor( "0x0000ffff" )
moonbase.video.clear( )
```

8. Create a zip file named game.zip

9. Put main.lua into game.zip

10. Run moonbase executable


See the rest of the wiki for documentation on the moonbase engine and library.
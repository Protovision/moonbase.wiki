##### image:draw( rect )
Draws the image to the window. The first two numbers stored in _rect_ represent the x and y coordinates to draw to. _rect_ can contain two more numbers, specifying the width and height to scale the image to

##### image:drawBackground( )
Draws the image, scaled to fit the size of the entire window

##### image:drawClip( dest, source )
Draws a section of the image into the window. _source_ is an array containing the x coordinate, y coordinate, width and height to clip out of the image. _dest_ is an array containing the x and y coordinates to draw the image to in the window. _dest_ may also contain two more numbers specifying the width and height to scale the image to

##### image:getSize( )
Returns an array containing the width and height of the image

##### image:getAlpha( )
Returns a normalized number from 0.0 to 1.0 representing the alpha level of the image

##### image:setAlpha( alpha )
Sets the alpha level of the image. _alpha_ is a normalized number from 0.0 to 1.0

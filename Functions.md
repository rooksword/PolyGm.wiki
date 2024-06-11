PolygonCreate(_x, _y, _layer, _colour, _alpha, _sprite);

PolygonDuplicate(_polygon, _x_offset, _y_offset);

To add a point to a polygon, use an array_ function to push or insert a Vec2 point into one PolyGmShape's 'array' array.

PolygonPointMove(_p, _x, _y);

To move a polygon, iterate through the points of one PolyGmShape's 'array' array and use the above function.

PolygonRotate(_spd);

PolygonPointDelete(_p);

To delete a polygon, use instance_destroy( the instance of PolyGmShape you wish to delete).

Calculate polygon bounding box

Scale polygon (to document - not abstract enough in the code yet)

PolygonSprite(_sprite);

To change the colour or shape of a Polygon, set it's 'colour' and 'alpha' variable to a colour (i.e. c_white, make_colour_rgb(255, 255, 255), etc.)

PolygonFlip(_shape, _horizontally);
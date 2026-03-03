Lane Classification Logic

Vehicles are classified into the right lane using cross-product geometry.

Given a lane line defined by two points (x1, y1) and (x2, y2):

A vehicle center point (x, y) is considered part of the right lane if:

(x - x1)*(y2 - y1) - (y - y1)*(x2 - x1) > 0

This geometric method ensures reliable lane separation based on position relative to the lane boundary.
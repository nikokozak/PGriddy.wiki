## The PointGrid Class

- [Constructing a PointGrid](PointGrid#Constructing-a-PointGrid)
- [Drawing a PointGrid](PointGrid#Drawing-a-PointGrid)
- [Coloring a PointGrid](PointGrid#Coloring-a-Grid)
- [Iterating through GridPoints](PointGrid#Iterating-through-GridPoints)
- [Getting GridPoints](PointGrid#Getting-Points)
- [Weighting a PointGrid](PointGrid#Weighting-a-PointGrid)
- [Images](PointGrid#Images)
- [Gradients](PointGrid#Gradients)
- [Noise](PointGrid#Noise)


### Constructing a PointGrid

```
new PointGrid(int centerX, int centerY, int xPoints, int yPoints, int spacingX, int spacingY);
new PointGrid(Point centerPoint, int xPoints, int yPoints, int spacingX, int spacingY);
new PointGrid(PointGrid pg);
new PointGrid(PointGrid pg, ArrayList<ArrayList<GridPoint>> al);
```
Attributes:
- `centerX`, `centerY`: center coordinates of grid in pixels.
- `xPoints`, `yPoints`: number of columns and rows of points.
- `spacingX`, `spacingY`: spacing between each point in pixels.
- `pg`: another PointGrid to clone.
- `al`: a nested list of points to replace `pg`'s points when created.

### Drawing a PointGrid

```
myPointGrid.draw() <-- Draws points as simple Processing point()s.
myPointGrid.draw(int type)
myPointGrid.draw(int type, boolean weight)
myPointGrid.draw(int type, float size, boolean weight)
```
Attributes:
- `type`: 0 - draw as point(), 1 - draw as circle(), 2 - draw as square().
- `weight`: whether to apply an alpha value to the points according to their weight (0 -> transparent, 1 -> opaque).
- `size`: the size of the shape set in `type`.

### Coloring a Grid

These methods apply color to all points in a PointGrid indiscriminately, except for the methods that accept a Selection as a parameter.

```
myPointGrid.color(int gs);
myPointGrid.color(int r, int g, int b);
myPointGrid.color(int r, int g, int b, int a);

myPointGrid.color(int gs, Selection s);
myPointGrid.color(int r, int g, int b, Selection s);
myPointGrid.color(int r, int g, int b, int a, Selection s);
```
Attributes:
- `gs`: grayscale value to apply [0-255].
- `r`, `g`, `b`: red, green, and blue values to apply [0-255].
- `a`: alpha value to apply [0-255].
- `s`: Selection limiter - color will only be applied inside the Selection `s`.

### Iterating through GridPoints

The GridPoints belonging to a particular PointGrid are stored in the `.points` field as a nested `ArrayList`. Instead of iterating over them directly, you should try and use the custom iterator for the class.

```
for (Grid_Point point : myPointGrid) {
   ...do something with point...
   circle(point.xPos, point.yPos, point.weight);
}
```

### Getting Points

Getting points from a PointGrid will return a __PointList__ containing references to said GridPoints if the result of the operation is more than one GridPoint selected. This PointList can be operated on, and has many of the same methods a PointGrid has.

#### `get_point` | `get_point_safe`

```
GridPoint p1 = myPointGrid.get_point(int col, int row);
GridPoint p2 = myPointGrid.get_point_safe(int col, int row);
```
Here, `get_point` will "wrap around" the grid if a given `col` or `row` value extends the actual number of rows or cols in a PointGrid. `get_point_safe` will instead throw an error if col or row are out of bounds.
Attributes:
- `col`, `row`: column and row of Grid_Point we want to retrieve.

#### `get_point_mirror` | `get_point_mirror_x` | `get_point_mirror_y`
`get_point_mirror` - gets point from the opposite quadrant of given point (i.e. mirrored across both X and Y axes).

`get_point_mirror_x` - gets point mirrored across X axis.

`get_point_mirror_y` - idem, Y axis. 
```
GridPoint p1 = myPointGrid.get_point_mirror(int col, int row);
GridPoint p2 = myPointGrid.get_point_mirror_x(int col, int row);
GridPoint p3 = myPointGrid.get_point_mirror_y(int col, int row);
```
Attributes:
- `col`, `row`: column and row of reference GridPoint.

#### `get_row` | `get_column`
Get PointList of points corresponding to either a row or a column of PointGrid.

```
PointList p1 = myPointGrid.get_column(int col);
PointList p2 = myPointGrid.get_row(int row);
```
Attributes:
- `col`, `row`: index number of column or row we want.

#### `get_every`
Gets points by skipping over columns and rows while iterating through PointGrid.

```
PointList p1 = myPointGrid.get_every(int cols, int rows);
```
Attributes
- `cols`, `rows`: how many `cols` to skip between each GridPoint, idem for `rows`.

#### `get_points_by_weight`
Gets PointList of points that fall between a certain range [floor, ceil) of weights.

```
PointList p1 = myPointGrid.get_points_by_weight(double floor, double ceiling);
```
Attributes:
- `floor`: bottom cutoff of weights (below this they won't be selected).
- `ceiling`: top cutoff of weights (above this they won't be selected). Exclusive.

#### `get_region`
Gets PointList of points within a given rectangular region of a PointGrid.

```
PointList p1 = myPointGrid.get_region(int col0, int row0, int col1, int row1);
```
Attributes:
- `col0`, `row0`: Grid coordinates of top-left point of rectangle to select.
- `col1`, `row1`: Grid coordinates of bottom-right point of rectangle to select.

#### `get_line` | `get_line_No_Op`
Gets a rasterized line from a grid. Implements a modified rasterizing algo by Alois Zingl (http://members.chello.at/~easyfilter/Bresenham.pdf). `No_Op` version does not implement a rasterizing algo, instead it simply naively samples points.

```
PointList line = myPointGrid.get_line(int col0, int row0, int col1, int row1);
PointList line = myPointGrid.get_line_No_Op(int col0, int row0, int col1, int row1);
```
Attributes:
- `col0`, `row0`: Grid coordinates of line start.
- `col1`, `row1`: Grid coordinates of line end.

#### `get_polyline`
Gets a rasterized polyline from grid.

```
PointList polyline = myPointGrid.get_polyline(PointList pl, boolean closed);
```
Attributes:
- `pl`: A PointList of GridPoints that serve as vertices of the polyline.
- `closed`: Whether to close off the polyline or not.

#### `get_polyline_fill`
Gets a polyline, and all points within it.
*MIGHT be buggy with extreme shapes.

```
PointList polygon = myPointGrid.get_polyline_fill(PointList pl);
```
Attributes:
- `pl`: A PointList of GridPoints that serve as vertices of the polyline.

#### `get_circle`
Gets a circle of GridPoints.

```
PointList circle = myPointGrid.get_circle(int col, int row, int radius);
```
Attributes:
- `col`, `row`: column and row of circle centerpoint.
- `radius`: radius of circle.

#### `get_circle_fill`
Gets a circle of GridPoints, and all points inside it.

```
PointList filledCircle = myPointGrid.get_circle_fill(int col, int row, int radius);
```
Attributes:
- `col`, `row`: column and row of circle centerpoint.
- `radius`: radius of circle.

#### `get_pattern`
Gets a pattern of GridPoints from a PointGrid. The actual pattern used to sample for GridPoints is provided to the function is a List<Integer>, with numbers 0-7 representing relative directions from previous point in pattern. The code below will start at a given col, row, and sample the point immediately below the first, then the next below that, the next below that, then the point to the bottom-right of the last, etc.

```
List<Integer> pattern = Arrays.asList(4, 4, 4, 3, 3, 0, 0, 2, 2);
PointList myPattern = myPointGrid.get_pattern(int col, int row, List<Integer> patternList, int reps, boolean overflow);
```
Attributes:
- `col`, `row`: initial coordinates of grid where patterning sampling will start from.
- `patternList`: a List<Integer> containing numbers representing directions in which to move relative to the previous point while sampling.
- 0: top, 1: top-right, 2: right, 3: bottom-right, 4: bottom, 5: bottom-left, 6: left, 7: top-left. 
- `reps`: how many steps will be taken before the sampling algorithm ends.
- `overflow`: whether to wrap around the grid if the sampling overflows over the edge, or stop the algorithm when this happens.

### Weighting a PointGrid
As with the `color` methods, these will apply to all GridPoints in a PointGrid equally unless provided with a Selection.

#### `weight`
```
myPointGrid.weight(double w);
myPointGrid.weight(double w, Selection s);
```
Attributes
- `w`: set all GridPoints to this weight (capped at 1.0).
- `s`: limit GridPoints affected to this Selection.

#### `weight_add`
```
myPointGrid.weight_add(double w);
myPointGrid.weight_add(double w, Selection s);
```
Attributes
- `w`: add this weight to all GridPoints (capped at 1.0).
- `s`: limit GridPoints affected to this Selection.

#### `weight_multiply`
```
myPointGrid.weight_multiply(double factor);
myPointGrid.weight_multiply(double factor, Selection s);
```
Attributes
- `factor`: multiply all weights by this factor (result capped at 1.0).
- `s`: limit GridPoints affected to this Selection.

#### `weight_reset`

Resets all weights in PointGrid to 1.0.
```
myPointGrid.weight_reset();
myPointGrid.weight_reset(Selection s);
```
Attributes
- `s`: limit GridPoints affected to this Selection.

#### `filter`

Sets all weights outside this threshold to 0.0.
```
myPointGrid.filter(double floor, double ceiling);
myPointGrid.filter(double floor, double ceiling, Selection s);
```
Attributes
- `floor`, `ceiling`: lower and upper limits - every point outside this weight range will be set to 0.0.
- `s`: limit GridPoitns affected to this Selection.

### Images

#### `image`
Applies a `PImage` to a PointGrid, meaning GridPoints in the PointGrid are weighted according to brightness values in a provided PImage. The PImage can be moved around, used to subtract or blend weight. Can be used as a movie player as well.

```
PImage myPImage...

myPointGrid.image(PImage img, String mode, int shiftX, int shiftY, boolean subtract, boolean blend, double opacity);
```
Attributes
- `img`: PImage to apply.
- `mode`: One of: "r" (reds), "g" (greens), "b" (blues), "l" (luma) <- the sampling mode to use.
- `shiftX`: shift the image left (-) or right (+)
- `shiftY`: shift the image up (+) or down (-)
- `subtract`: whether to subtract the new weights from previous weights (only works in blend mode).
- `blend`: whether to blend new weights with previous weights.
- `opacity`: opacity value of new weights.  

### Gradients

#### `applyGradient`
Applies a `Gradient` to a PointGrid. For more info, see Gradient page.

```
myPointGrid.applyGradient(Gradient g);
```
Attributes
- `g`: Gradient to apply.

### Noise

#### `applyNoise`
Applies a `Noise` to a PointGrid. For more info, see Noise page.

```
myPointGrid.applyNoise(Noise n);
```
Attributes
- `n`: Noise to apply.

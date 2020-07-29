## The PointGrid Class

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
- `weight`: whether to color the points according to their weight (0 -> 1, black -> white). Useful for debugging.
- `size`: the size of the shape set in `type`.

### Iterating through GridPoints

The GridPoints belonging to a particular PointGrid are stored in the `.points` field as a nested `ArrayList`. Instead of iterating over them directly, you should try and use the custom iterator for the class.

```
for (Grid_Point point : myPointGrid) {
   ...do something with point...
   circle(point.xPos, point.yPos, point.weight);
}
```

### Getting Points

#### `get_point` | `get_point_safe`
Getting points from a PointGrid will return a __PointList__ containing references to said points. This PointList can be operated on, and has many of the same methods a PointGrid has.

```
Grid_Point p1 = myPointGrid.get_point(int col, int row);
Grid_Point p2 = myPointGrid.get_point_safe(int col, int row);
```
Here, `get_point` will "wrap around" the grid if a given `col` or `row` value extends the actual number of rows or cols in a PointGrid. `get_point_safe` will instead throw an error if col or row are out of bounds.
Attributes:
- `col`, `row`: column and row of Grid_Point we want to retrieve.


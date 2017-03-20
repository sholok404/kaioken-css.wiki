## Installation
Installing Kaioken CSS is very simple. Just link the kaioken.css file to your webpage.

## Basic template
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title></title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="css/kaioken.css">
  </head>
  <body>
    <!-- Add your application code below this -->
    <h1>Hello, world!</h1>
  </body>
</html>
```

## The Grid
The Kaioken CSS grid is very similar to that of Bootstrap; it has 12 columns so you don't have to learn anything new to get started. However, it also has many more features unavailable in Bootstrap.

To create a grid, use the `grid` class. It will create a container for you to place your columns in. As mentioned before, the limit is 12 columns. More than that and it will stack no matter the viewport. If you don't want to use each column individually, you can group them to create wider columns. So, to create the layout you want, create a grid 
_(`<div class="grid">`)_. Then, add the desired number of columns 
_(tags with appropriate `.col-*` classes)_. Note that numbers in `.col-*` should always add up to 12 for each row.

### Example:
```
<div class="grid">
  <div class="col-4">
    col-4
  </div>
  <div class="col-6">
    col-6
  </div>
</div>
```

### Other grid classes
You can add these in the grids.
* `grid-between`: put an equal amount of space between the columns
* `grid-around`: put an equal amount of space around the columns
* `grid-top`: put everything at the top
* `grid-bottom`: put everything at the bottom
* `grid-middle`: vertically center your columns
* `grid-start`: put your columns first
* `grid-center`: horizontally center your columns
* `grid-end`: align everything at the end
* `grid-vertical`: make the grid vertical

### Other column classes
You can add these in the child elements of the grid.
* `col-first`: align itself to the left
* `col-last`: align itself to the right


## Media classes:
* `img`: makes images responsive
* `video`: makes videos responsive

## Helper classes:
* `hidden`: hides something visually from screen readers
* `invisible`: hides something visually from screen readers without affecting the layout
* `text-center`: (self explanatory)
* `clearfix`: Google it up
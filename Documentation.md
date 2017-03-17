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
The Kaioken CSS grid is quite different from the existing ones. The first thing is that it is possible to add working columns which don't have the sum of 12. As long as they're the same size it will work perfectly fine.

First you have to use the `grid` class to create a container for your grid. Create columns using the `col-*` class.
Replace the '*' with a number between 1 to 12 depending on how big you want it to be. Basically, it specifies what amount of space inside the grid the column should take up. Then there are the other classes like:
### Grid
* grid-between: put an equal amount of space between the columns
* grid-around: put an equal amount of space around the columns
* grid-top: put everything at the top
* grid-bottom: put everything at the bottom
* grid-middle: vertically center your columns
* grid-start: put your columns first
* grid-center: horizontally center your columns
* grid-end: align everything at the end
* grid-vertical: make the grid vertical

### Columns
* col-first: align itself to the left
* col-last: align itself to the right
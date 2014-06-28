<i>Turtles are one of my favorite animals.</i>

A turtle is playful way to represent a *graphic cursor*. Like a text cursor in word processor it can be moved around a *canvas*, or more generally a *space* and be instructed to draw. But instead of letters a turtle draws lines.

A turtle has a number of properties:

* location - where the turtle is in the canvas
* orientation - the direction the turtle is facing
* sprite - the image the turtle is using as its "shell".
* opacity - ghost turtles!

A turtle also is imagined to have a pen with which to write. The playful idea being that pen is attached to the turtle's tail which can be moved up or down in contact with the drawing surface. Pen's can have these properties:

* pen color - color of the line
* pen pressure - the weight to the line
* pen opacity - lines too can be *ghosty*
* pen stencil - a drawing pattern 

Here is the classic example of drawing a square.

    (graphics.turtles) use

    4 repeat
      100 forward
      90/360 right

Unlike the traditional logos, angles are measured from 0 to 1 in clockwise direction, or 0 to -1 in counter-clockwise direction, where zero is at 12 o'clock. To use another measure of angle simply use a ratio. For instance, to use degrees divide by 360, e.g. `90/360`. Or to use radians divide be 2&pi; or &tau;, e.g. `x/tau`.

Point the turtle in a specific direction. 0 is due north, 1/4 is right, 1/2 down and 3/4 left.
Can also use labels such as `:north`, `:southeast`, `:ssw`, `:up`, `:right`, etc.

### Available Commands

| Command           | Signature              | Description                                                |
|-------------------|------------------------|------------------------------------------------------------|
| **`hide`**        |                        | Hide the turtle.                                           |
| **`show`**        |                        | Show the turtle.                                           |
| **`up`**          |                        | Disengage pen.                                             |
| **`down`**        |                        | Engage pen.                                                |
| **`weight`**      | `size`                 | Set pen pressure. The `size` is the width of line to draw. |
| **`color`**       | `red green blue`       | Set the color of the pen.                                  |
| **`scale`**       | `distance measure`     | Set the scale of the canvas.                               |
| **`turn`**        | `angle -- +gui`        | Adjust orientation -1 to 1 clockwise.                      |
| **`right`**       | `angle -- +gui`        | Same as `turn` but 0 to 1. (alias `rt`)                    |
| **`left`**        | `angle -- +gui`        | Same as right but counter-clockwise. (alias `lt`)          |
| **`orient`**      | `direction -- +gui`    | Point turtle in specific direction.                        |
| **`move`**        | `distance -- +gui`     | Move turtle. (alias `mv`)                                  |
| **`forward`**     | `distance+ -- +gui`    | Move forward. (alias `fd`)                                 |
| **`backward`**    | `distance+ -- +gui`    | Move backward. (alias `bd`)                                |
| **`swing`**       | `radius angle -- +gui` | Move in a arc. (alias `arc`)                               |
| **`dress`**       |                        | Change turtle's shell.                                     |
| **`spawn`**       | count -- [turtle]      | Create more turtles!                                       |
| **`ruler`**       | `( ... )`              | Create a ruler.                                            |

Multiple turtles can be created using **spawn**, which returns a n-tuple of turtles, the first of which is the original turtle.

    3 spawn  -> [ turtle turtle1 turtle2 ]

A ruler is used to create an edge beyond which the turtle can not travel.

Built in shapes, but if you are new to turtle graphics you should definitely learn how to write these yourself with the above commands.

    circle    (radius)
    ellipse   ( ... )
    rectangle (width height)

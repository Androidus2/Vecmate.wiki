# Description

The first version of our program contains the basic drawing features. It works with vectors to ensure quality at any resolution.

# Tools

- Brush
    - The brush tool traces the points over which the user wants to draw.
    - Once in a small interval of time (100ms) it takes all the recorded points and transforms them into 2 points, with a bezier curve between them, which imitates the original shape as closely as it can.
    - Once the user finishes the brush stroke, another processing step is done, in which points which don't contribute much detail are being grouped to reduce the total amount of points in the scene.
    - After the brush stroke is processed, it is then turned into a shape and the program creates new paths which trace the contour, resulting in shapes which can be filled or erased.
    - This shape is filled with the selected color.
- Eraser
    - The eraser tool works like the brush, but the intermediary shapes are traced in a transparent red color and at the end the final shape is subtracted from the other shapes in the scene.
- Bucket
    - The bucket tool looks at a rasterized version of the scene and does a flood fill to determine a general area that it should fill.
    - After that, it looks at the pixels to try to determine where it should put the new shape's points.
    - This creates a new shape, so it does not change the color of an existing shape.
    - The created shape is filled with the selected color.

# Other features

- The user can select the brush / eraser size and the brush / bucket color using a default color picker which also supports selecting screen colors.
- The user can save and load the scenes from a special format.
- The user can export the scene to either PNG, JPEG or SVG.
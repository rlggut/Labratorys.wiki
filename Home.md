This repository is used for practice. Mostly, it will be one file per task.

## Lab: Vectrors (java)
This task about vector class, which is written on java.
For vector were used three 'double' type for coordinate.
Several methods have been created, such as getting the length, angles, realise sum/diff for vectors. To use the coordinates, the get and set methods are used.
Some of theese funtion shown in main class.

## Lab: Mask (python)
This task is related to entering byte/bit positions or position boundaries.
On input, write the positions of a byte or bit in a particular byte (write it with byte pos + dot +bit pos), or position boundaries.
The program will return a dictionary with the position and a mask for it.

## Lab: Matrix (python)
This Matrix class is part of the task of the problem of a computer vision.
Mainly, it will be used for image filter operators such as Kenny, Sobel etc.
Also in this task are implemented base operations, like sum/diff, multiplication (with other matrix or numbers).

## Lab: CombLetter (python)
Two problems for finding the number of combinations of letters with some addition rules.
For the solution, a custom class was used, which
can iterate over all options for a fixed number of places a fixed number of things and check for repetitions (if needed for task)

## Lab: MaskingFoto (python)
This is a second part of project of own realisation computer vision task.
In this app, you must choose pic (*.png or *.jpg), which will be used to lay filter.
The filter is set by two matricies ('Matrix' class) on GUI.
After pic was choosed, near choose button will be set 3 image:
* choosen pic
* grayscale image
* pic with filter

In addition, there is a field to set edge value for the filter. If it changes (by spin or if 'recalc' button is pressed), the last pic will be recalculated.

## Lab: MaskEdgeFinding (python)
This is similar to the previous image processing lab. First, a photo is selected and its manual selection of transition boundaries between monotonous areas. And the threshold number is selected most accurately, at which the specified matrix filter is closest to manual processing.

## Lab: TestMaker (pascal/python)
A program for generating small programming tests. Creates a file with an extension *.doc, already formatted as a small test, with date, class, and variant. Variant number - test generation key.

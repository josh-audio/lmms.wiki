# VectorGraph

![image](https://i.imgur.com/a1BFkTh.gif)

## Overview

This widget is a graph. It is currently implemented in the Waveshaper 2 plugin, but there are many more potential applications that could be realized with minimal modification to the graph code.

Unlike the current automation system, points cannot replace other points or move past them. This provides for a system that is much easier to use effectively.

## Design

The graph stores a set of points, each with a float value for their x and y positions on the graph. Currently the values must be from 0 to 1. For some applications it may be useful to change this.

CalculateSample(input) is used to get the y value of the graph at a given x value. The input and output are both 0 to 1 values.

The adding and removing of points on the graph is taken care of internally by the user interface. It is however possible to do this from the outside as well as to completely replace the points inside with a new set.

Points can be retrieved using myModel.getPoint(index) and can have their internal state modified. You can change their tension values and curve types, and prevent them from moving in either the x or y directions by using lockX() and lockY().

myModel.tryMove(index, x, y) attempts to move a point to a new location. If the requested location is too far in either the x or the y direction, the point will be moved as far as possible.

The graph currently complies with the new UI and is based on the waveshaper design.
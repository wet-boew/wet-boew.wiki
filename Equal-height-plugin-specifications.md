## Description
The equal height plugin equalises the heights of multiple elements if they are rendered on the same baseline.

## How to use
To trigger the equal height plugin, add the class `wb-eqht` to the element containing the elements whose height you want to equalise.

## Configuration options
The equal height plugin has no configuration options.

## User interface
The equal height plugin has no user interface.

## Triggering events
* Page load
* Text resize
* Window width resize
* Window height resize
* DataTable draw

## Functionality

### Determining if two elements are on the same baseline

`t' <= (t + h) && (t' + h') >= t`

The top of the target element is not beyond the combined top and height of the base element and the combined top and height of the target element are not beyond the top of the base element.
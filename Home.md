Welcome to the tikloo wiki! There's nothing here for you. Sorry.

todo:
=====

* timer
* tooltip
* text entry
* tabbed widget
* slider
* context menu
* 
* 
* optimize

layers
======
* currently an array
* need to traverse while drawing bottom to top
* while event distributing top to bottom
* some layers will ignore events
* widgets will change layers (tabs,tips), usually (always?) from N to 0 or back
* would be nice if layer array were always sorted and redraw didn't have to search/iterate
* also want to avoid calling function to set or change layer.
* 
* I think the 2 last points are competing goals.

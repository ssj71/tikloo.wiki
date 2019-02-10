Welcome to the tikloo wiki! There's nothing here for you. Sorry.

todo:
=====

* tabbed widget
* scroll bar
* context menu
* file selector
* combo/spinbox
* optimize
* document

layers
======
* currently an array
* need to traverse while drawing bottom to top
* while event distributing top to bottom
* some layers will ignore events (layer 0)
* widgets will change layers (tabs,tips), usually (always?) from N to 0 or back
* must always use `tk_changelayer` for this

dep
====
* libcairo2-dev
* libharfbuzz-dev

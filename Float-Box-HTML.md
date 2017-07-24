# Float Box HTML Structure
```html
<div class="col-md-5 col-sm-2 col-xs-12 pull-right">
  <!-- float-box -->
  <div id="float-box" style="width: 457px;">
    <!-- float-box-tabs -->
    <ul id="float-box-tabs">
      <li><a id="float-box-create-tab" data-toggle="tab" data-target="float-box-create">Create</a></li>
      <li><a id="float-box-read-tab" data-toggle="tab" data-target="float-box-read">Read</a></li>
      <li><a id="float-box-update-tab" data-toggle="tab" data-target="float-box-update">Update</a></li>
    </ul>
    <!-- float-box-positioner -->
    <div id="float-box-positioner" ng-mousedown="draggable_on()">
      <a ng-if="!draggable_disabled" class="btn btn-primary float-box-positioner-btn" ng-click="draggable_off()"><i class="fa fa-location"></i></a>
    </div>
    <!-- float-box-container -->
    <div class="float-box-container tab-content" style="height: 500px;">
      <!-- float-box-create -->
     <float-box-create class="tab-pane active" ng-include="'/assets/views/demos/float_box/create.html'"></float-box-create>
      <!-- float-box-read -->
      <float-box-read class="tab-pane" ng-include="'/assets/views/demos/float_box/read.html'"></float-box-read>
      <!-- float-box-update -->
      <float-box-update class="tab-pane" ng-include="'/assets/views/demos/float_box/update.html'"></float-box-update>
    </div>
  </div>
</div>
```

Before we get into the building blocks of the float box, it should be noted that the height, width and position of the float 
 box are not defined in this library.  The width is set in the `#float-box` element and the height is set in the `float-box-container` element.

## Width of float-box
By default the float box fits the width of the screen on mobile, but doesn't have a fixed width.  If you look at my example above, you will notice the inline css.
```html
  <!-- float-box -->
  <div id="float-box" style="width: 457px;">
```
This defines a fixed width for the float-box.  In general it is better to use a class for this rather than inline css.

## Height of float-box
Similar to width, the height of the float box needs to be set as well.  Unlike the width, the height should be defined in the float-box-container rather than the float-box itself.  I will go into the importance of the float-box-container later, but for now all you need to know is that the container is the scrollable element of the float-box
```html
    <!-- float-box-container -->
    <div id="float-box-container" class="tab-content" style="height: 667px;">
```
## Position of float-box
On a mobile screen the float-box will position itself in the center of the screen, and on md and lg widths (width < 1200px) the float-box will position itself 30px from the right side of the screen.  The purpose of this is so the float-box will float over whatever to the left of the float-box.  This may seem strange, but this functionality is for UX purposes.  In Arie's words, we don't want the float-box to snap from place to place, we want it to gradually float over what is on its right.  The premiss being that there is a table to the left of the float-box and most of the content on the right side of the table isn't as important.  You will notice that for my example I use the html below to position my float-box.
```html
<div class="col-md-5 col-sm-2 col-xs-12 pull-right">
  <!-- float-box -->
  <div id="float-box" style="width: 457px;">
```

# Basic Structure

## #float-box
The top level container all other elements located in.
```html
  <!-- float-box -->
  <div id="float-box" style="width: 457px;">
```

### #float-box-tabs
The float-box-tabs are a set of invisible tabs that are used to navigate through the create, read and update interfaces.  The content of these tabs will be discussed later in this documentation. 
```html
    <!-- float-box-tabs -->
    <ul id="float-box-tabs">
      <li><a id="float-box-read-tab" data-toggle="tab" data-target="#float-box-read">Read</a></li>
      <li><a id="float-box-update-tab" data-toggle="tab" data-target="#float-box-update">Update</a></li>
      <li><a id="float-box-create-tab" data-toggle="tab" data-target="#float-box-create">New</a></li>
    </ul>
```

### #float-box-positioner
The float-box-positioner can be seen in non mobile interfaces and is used to move the float-box to fixed spot on the screen.  In short, this div can be used to drag the float-box to the position you would like.
```html
    <!-- float-box-positioner -->
    <div id="float-box-positioner" ng-mousedown="draggable_on()">
      <a ng-if="!draggable_disabled" class="btn btn-primary float-box-positioner-btn" ng-click="draggable_off()"><i class="fa fa-location"></i></a>
    </div>
```
#### draggable_on
The `ng-mousedown=draggable_on()` function allows the div to be draggable.  The actual function `draggable_on` function is created with the float-box initialization in the controller.
#### draggable_off
The `ng-click="draggable_off()` function removes the fixed positioning from the float-box.  This function is created with the float-box initialization in the controller.

### #float-box-container
The float-box-container is where the height of the float-box is set and where the create, read and update tabs are located in the float box.
```html
    <!-- float-box-container -->
    <div id="float-box-container" class="tab-content" style="height: 667px;">
```
#### #float-box-create
[Full Article](https://github.com/farviewsoft/planomatic-planoadmin-ng/wiki/Float-Box-Create-Page)

```html
      <!-- float-box-create -->
      <div id="float-box-create" class="tab-pane">
        <div ng-include="'/assets/views/create.html'" ></div>
      </div>
```

#### #float-box-read 
[Full Article](https://github.com/farviewsoft/planomatic-planoadmin-ng/wiki/Float-Box-Read-Page)

```html
      <!-- float-box-read -->
      <div id="float-box-read" class="tab-pane">
        <div ng-include="'/assets/views/vendors/read.html'" onload="float_box_read_partial_loaded()"></div>
      </div>
```

#### #float-box-update 
[Full Article](https://github.com/farviewsoft/planomatic-planoadmin-ng/wiki/Float-Box-Update-Page)

```html
      <!-- float-box-update -->
      <div id="float-box-update" class="tab-pane">
        <div ng-include="'/assets/views/update.html'"></div>
      </div>
```
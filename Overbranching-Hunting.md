The intent of this page is to illustrate how to use the OTP visualizer to investigate scenarios that give rise to an inefficient amount of branching during the execution of the route planning algorithm.

First, generate a graph of about medium size. Portland Oregon including Trimet's GTFS is about the right size.

Next, start up the visualizer using a debugger. Eclipse's debugger works great.

![](https://raw.githubusercontent.com/wiki/opentripplanner/OpenTripPlanner/visualizer/001.png)

The basic layout of the visualizer is a little messy. You should see three tabs at the top, a pane on the right, several panes on the left, and a map in the middle.

![](https://raw.githubusercontent.com/wiki/opentripplanner/OpenTripPlanner/visualizer/002.png)

Zoom in with your mouse scrollwheel, then left click a part of the map. All nearby nodes will show up in the "Vertices" pane on the left.

![](https://raw.githubusercontent.com/wiki/opentripplanner/OpenTripPlanner/visualizer/003.png)

Click on one with a node name starting with "osm:node:", and then click the "set source" button at the top left of the visualizer. Click on another part of the map, and select a different node from the "Vertices" pane, and then click "set sink". Finally, click the button labeled "path search".

After a short animation, you should see something similar to this.

![](https://raw.githubusercontent.com/wiki/opentripplanner/OpenTripPlanner/visualizer/004.png)

There's a lot going on here, so let's simplify the map a little.
---
title: "Hello World Tutorial: part 2 - Inspecting Interactions"
embeddedImages:
  - ../images/settings_debug.png
  - ../images/hello_world_sequence.png
---

import Video from "../../components/Video";

Using the `Diagram trace tool`, you can actually look at the messages past between the SOs. This is very helpful when debugging more complicated SO interactions.

<center>
<Video videoTitle="HelloWorldTut2" youtubeID="q4zsm3sVu4U" />
</center>

### Inspecting Interactions on `Simulated` Backend

1.To create the traces, you will need to set Syncer Debug level to `Debug` from the Unity Tool bar `GPF -> Settings`, also make sure `Backend Type` is set to `Simulated`.

  <center><img src ="/images/settings_debug.png" alt="Settings" style="zoom:75%; " /></center>

2.Next run `HelloWorldTest` from `Test Runner`.

3.Now Open the diagram tool by going to `GPF -> Launch Trace Diagram Tool`. Your browser window should open the url https://gameplumbers.com/extra/trace_diagram_tool/index.html

4.Inside your browser, click `Choose File` and navigate to the `Temp/Traces` folder inside the unity project.

5.You should see a `simcloud.csv` as well as a .csv named after a number. You can open either. `simcloud.csv` represents a holistic view of the traffic, while the number csv represents the view from a single client. Sometimes unit tests will mock up traffic from multiple clients (using several instances of `Syncer`), and this will produce multiple .csv files. In the case of HelloWorld, there is very little different between the two files. After you have viewed both files delete them.

### Inspecting Interactions on `Cloud` Backend

1.Switch your server to remote from `GPF->Settings`.

2.Clear the database with `GPF -> Clear DB`.

3.Run the test again.

4.Go to the AWS Console and find the `DynamoDB` `Update` table. Select all the rows (in this case it's just one), and `export to .csv`.

5.Open the file you just downloaded in the `Diagram Trace Tool`.

Looking at traces, both locally and remotely and from the perspective of different clients is very useful for debugging more complicated SO interactions.

<center><h2>Congratulations! You are able to inspect the interactions between your Server Objects.</h2></center>

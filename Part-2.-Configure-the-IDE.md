Back on the Electric Imp IDE page you should see that a new device has shown up under "Unassigned Devices" in the left toolbar. It will just be a string of letters and numbers but it should match the one shown on the app.

Click the "Create New Model" button at the top of the toolbar, make sure your new device is checked, and enter the name you'd like to give your Imp. "Models" are really applications, while "devices" are the physical hardware. I called my model "Test". I also changed my device's name from that long string to "My April" by clicking the Settings wheel to the right of it's name.

<p align="center"><img width="617" alt="screen shot 2016-01-20 at 1 42 45 pm" src="https://cloud.githubusercontent.com/assets/10930201/12460901/bd01cffe-bf7b-11e5-8e46-62e62894fb7b.png"></p>

You can read more about Electric Imp Models and Devices [here](https://electricimp.com/docs/resources/ideuserguide/#3-0).

The "Workspace" is the area to the right of the toolbar. You'll notice that there are two windows for code - one for "Agent" and one for "Device". The agent and device code work together to form a complete application. Device code runs on the physical imp-enabled device. Agent code runs on a server in the Electric Imp cloud.

You can read more about the Electric Imp IDE, Agents, and Devices [here](https://electricimp.com/docs/gettingstarted/ide/).

To test sending a message from your device, simply type
```squirrel
server.log("Hello from the device!")
```
in the Device code pane on the right and click the "Build and Run" button. Look at the logs pane below the Agent and Device code panes to see
```squirrel
[Device] Hello from the device!
```
print.

At first this language might look familiar, but it's actually Electric Imp's own C-ish language called [Squirrel](https://electricimp.com/docs/squirrel/)!

Now to actually read from some sensors!

[<< Part 2: Connecting To WiFi](Part-2.-Connecting-To-WiFi) - [Part 3: Adding Sensors >>](Part-3.-Adding-Sensors)
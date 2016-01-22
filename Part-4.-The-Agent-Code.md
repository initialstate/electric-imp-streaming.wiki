Now copy the [envTailAgent.nut](https://github.com/InitialState/electric-imp-streaming/blob/master/envTailAgent.nut) file into your Agent code window:
<p align="center">
<img width="300" src="https://cloud.githubusercontent.com/assets/10930201/12519164/c7afe80e-c102-11e5-9336-6803c7ac51e6.png">
</p>
```squirrel
// Agent Code
// Adapted from Electric Imp's "Weather Station" example: https://electricimp.com/docs/tails/weatherstation/
#require "InitialState.class.nut:1.0.0"

// Establish a local variable to hold environmental data
local lastReading = {};
lastReading.pressure <- 1013.25;
lastReading.temp <- 22;
lastReading.day <- true;
lastReading.lux <- 300;
lastReading.humid <- 0;

// Initialize the Initial State streamer with Access Key (required),
// Bucket Key (optional), and Bucket Name (optional)
is <- InitialState("Your_Access_Key","imptail",":smiling_imp: Electric Imp + Env Tail");

// Add a function to post data from the device to your stream

function manageReading(reading) {
    // Note: reading is the data passed from the device, ie.
    // a Squirrel table with the key 'temp'

    // Print to the device logs that data is being posted
    server.log("manageReading called");
    
    // Create strings that round readings to 2 decimal places
    local tempString = format("%.2f", reading.temp);
    local humidString = format("%.2f", reading.humid);
    local pressString = format("%.2f", reading.pressure);
    local luxString = format("%.2f", reading.lux);

    // Send a particular message based on certain readings
    local day = reading.day;
    
    if (day == true) {
        dayString <- ":city_sunset:";
    } else {
        dayString <- ":night_with_stars:";
    }

    local diff = reading.pressure - lastReading.pressure;
    
    if (diff > 0) {
        diffString <- ":arrow_up: Rising";
    } else {
        diffString <- ":arrow_down: Falling";
    }
    
    // Send an array of events to Initial State
    is.sendEvents([
        {"key": ":thermometer: temperature (C)", "value": tempString},
        {"key": ":sweat_drops: humidity (%)", "value": humidString},
        {"key": ":balloon: pressure (hPa)", "value": pressString},
        {"key": ":arrow_up_down: pressure is", "value": diffString},
        {"key": ":alarm_clock: day or night?", "value": dayString},
        {"key": ":bulb: light level (lux)", "value": luxString},
    ], function(err, data) {
        if (err != null) server.error("Error: " + err);
    });
    
    lastReading = reading;
}


// Register the function to handle data messages from the device
device.on("reading", manageReading);
```

**Remember to put your unique access key on line 15!**

Here we are accessing the device readings and converting them to strings for streaming. We are also basing whether it is day or night on the light level and whether the pressure is rising or falling on the previous pressure.

Now Build and Run!

![impide](https://cloud.githubusercontent.com/assets/10930201/12519205/0194a190-c103-11e5-8915-87f8593810e9.png)

[<< Part 4: The Device Code](Part-4.-The-Device-Code) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)
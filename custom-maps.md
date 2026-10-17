
# Maps in Truckers GPS Pro

> from v1.62

TS-Maps is the default map used in Truckers GPS Pro. It is embedded into SimHub. Click on the map and drag it to explore different areas, find hidden roads easily or plan your journey. You can zoom in and out, and then click the Center button to follow your truck on its journey.

If you prefer a different map, Truckers GPS Pro allows you to switch to the map of your choice very easily. Other maps may offer different features, styles or interactions, catering to various preferences and needs.

Here are some free options:
- [Truck Dash](https://trucksim-dash.com/)
- [TruckNav-Sim](https://github.com/Rares-Muntean/TruckNav-Sim)
- [TruckersMP Map](https://map.truckersmp.com/)
- [ETS2 Online Map](https://ets2.online/map/ets2)
- [Trucky](https://hub.truckyapp.com/map)

And there are many more. **If the map has a URL, you can use it as a custom map in Truckers GPS Pro.**

### Switching to a Custom Map
I'll use [Truck Dash](https://trucksim-dash.com/) as an example to demonstrate how to switch maps in Truckers GPS Pro. 

Truck Dash is a [open-source python project](https://github.com/Nethercap/truck-companion) providing real-time navigation and loads of things to play with. This project and TruckNav-Sim are similar, but both are just great - check them out for yourself. They will enhance your gameplay experience.

After installing and setting up Truck Dash, you need to launch it and make sure it is running during your ETS2/ATS session. Copy the local URL provided by Truck Dash, which is usually something like `http://<your-ip>:27765/app/?local=1`. This URL will be used as the custom map URL in Truckers GPS Pro.

>Set Truck Dash up as you like, but ***untick** "Open the dashboard in my browser when Truck Dash starts."*, so you do not get multiple map windows open.

#### Editing Truckers GPS Pro
In SimHub, open the editor for Truckers GPS Pro dashboard. View the **Dashboard Variables**:

| Variable | value | result |
|----------|-------|--------|
| useCustomMap | false (or 0) | Use default TS-Maps |
| useCustomMap | true (or 1) | Enables a custom map |
| customMapUrl | 'http://127.0.0.1:27765/app/?local=1' | The URL of your custom map - must be in 'quotes'. If you are running SimHub on the same machine as the game, you can just use this default value provided for Truck Dash |

So clearly, if you want to use a custom map, you simply press the edit button next to each variable, set `useCustomMap` to `true` and provide the URL of your custom map in `customMapUrl`.

<img src=https://github.com/user0451/Truckers-GPS-Pro/blob/master/media/simhub_db_var1.png width=350 />

> ***SAVE the dashboard before exiting the editor to apply your changes.***

#### Setting up Truck Dash
Truck Dash has a lot of features, most of which I'm not displaying - I'm only interested in the map itself. Truck Dash allows us to customise the map interface, move or remove controls, and focus solely on the navigation aspect.

This is how the map starts up:

![truckdash](https://github.com/user0451/Truckers-GPS-Pro/blob/master/media/TruckDash1.png)

Three clicks later (hide the info panel, hide the truck commands and full screen the map), we get this:

![truckdash-custom](https://github.com/user0451/Truckers-GPS-Pro/blob/master/media/TruckDash2.png)

I've set a waypoint on the map for demonstration. The map can be zoomed as you like, displayed top down or in 3D view. You can change the colour or the waypoint line or move its buttons around to suit your preference. Use its settings page, which shows when the map is not in full-screen mode.

Truck Dash have done an amazing job in making the map interface highly customizable and user-friendly. 

So when you accept a job in game, the route will show on your map automatically.

#### In-game waypoints
When you set a manual waypoint in game (a rest stop for example, or a pin to a job pickup), no external app is able to grab that data. It is just not currently exposed to external applications.

When you **start** a job in game, data about your job source and destination is at this point available to external apps, and when used with your current location, the application can do what it will, in this case plan a route for you.

Use Truck Dash to add waypoints to its map manually when you need a detour or a rest stop. Press the 'Find nearby' button and search for the company name when you are picking up a job and you can simply click on the link provided to create the pickup waypoint - brilliant! During a job or journey, the route will adjust as you add rest stops or other waypoints.

### Summary
My example is using the map from Truck Dash to provide a seamless navigation experience for your ETS2/ATS adventures. But you can use any map you like, as long as it has an URL.

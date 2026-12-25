# Maps, OpenStreetMap data and its limits

## Apple Maps

The map, place search, routes and turn-by-turn instructions come from Apple Maps through MapKit. The Apple Maps logo and
Legal link shown on the map apply to that data.

## OpenStreetMap

Speed limits and the supplementary navigation information described below come from
[OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap contributors, available under the Open Database
License (ODbL). The app asks a public Overpass server for it (see the [privacy policy](PRIVACY.md)).

In the current version these lookups are switched off, so the app shows no OpenStreetMap limits, signs, lanes or junction
details and sends nothing to OpenStreetMap. The rest of this page describes how they work once they are turned on.

The app credits OpenStreetMap in Settings, in Offline Maps and in trip reviews that use its road data.

## What the supplementary information is

During any recorded drive, unless Look up limits while driving is turned off (it is on by default), the app can show the
posted speed limit for the road the car is on, and alert you when you are over it if speed alerts are on.

With Enhanced road guidance turned on, navigation can also add:

- traffic signals, stop signs and yield signs ahead on the route;
- lane arrows before a turn, recommending lanes;
- junction details: which side an exit leaves on, the exit number as signed, which exit of a roundabout to take, and a
  merge where a ramp's lane ends.

Apple Maps still provides the route and its instructions. The supplementary information is added to them and can change
what you see and hear, for example an added "Merge left" or a speed alert.

## Its limits

- OpenStreetMap is mapped by volunteers. A limit, sign or lane can be missing, out of date or wrong, and coverage differs
  from place to place.
- The app shows a speed limit only when the map states it clearly. A number without a unit is read as km/h, as
  OpenStreetMap defines it; limits that depend on time, weather or vehicle type are not shown as plain limits. Where the
  data is unclear the limit is left out and no alert is given.
- Lane arrows recommend lanes. The app cannot tell which lane you are in.
- When the server is busy or your phone is offline, the supplementary information is left out and Apple Maps guidance
  carries on without it.
- Road signs, signals and the conditions in front of you always come first. Never let the app override what the road
  tells you.

If you find wrong map data, the fix belongs in OpenStreetMap itself, where it helps everyone:
[openstreetmap.org/fixthemap](https://www.openstreetmap.org/fixthemap). Problems with how MyDrive reads or shows it are
welcome as issues here.

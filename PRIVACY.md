# Privacy policy

MyDrive keeps your driving records on your iPhone and, unless you turn it off, in a backup in your own iCloud. There is no
MyDrive account, and nothing reaches the developer: the app has no analytics, advertising or crash-reporting services, and
uses no third-party SDKs that contact a server.

What follows is every place the app can send something, what it sends and when. The same list is in the app under
Settings, so you can check it there too.

## What is kept on your iPhone

Trips, the GPS points of each drive, stays, parking, vehicles, fuel, service and expense records, and your settings are
stored in the app's own database on the phone. Turning off a feature or deleting a record removes it there. Delete All
removes everything, including the iCloud backup described below.

## What can leave your iPhone

**Apple Maps (MapKit).** Showing the map, searching for a place, suggesting the business you stopped at, finding places
along a road trip and working out routes, including routes for navigation. Sent through Apple's own system service: the
words you search for, the position of a stay and a radius, or the start, stops and destination of a route. While you
navigate, your current position and destination are sent when the route is worked out, and your position again whenever a
new route is needed. Not sent: your account, vehicle details or the rest of your history. Apple's handling of this is covered by Apple's privacy policy.

**Apple geocoder.** Street addresses and town names for a saved place, a stay, where the car is parked, where a drive
started and ended, and the towns in the driving atlas. Each position is sent on its own; not your route, times or anything
else about the drive.

**Apple speech recognition.** Voice search in navigation turns what you say into a place name. By default this happens on
the iPhone and nothing leaves it. If you turn off On-device only in Navigation settings, Apple's speech service may process
the audio. Nothing is recorded or kept by MyDrive.

**Apple's on-device model (optional).** On iPhones with Apple Intelligence, the assistant can answer questions it doesn't
recognise using Apple's on-device language model, if you turn on Answer other questions. It works from drive totals only,
runs on the iPhone, and sends nothing anywhere. It's off by default.

**Apple Weather (WeatherKit).** Only when you ask: forecasts for the stops of a planned road trip, the weather for one drive
when you tap Show conditions, and, if you turn it on, the weather on Home for where the car was last parked.

**Your iCloud Drive.** A backup of your MyDrive records, on by default and at the interval you choose, to your own iCloud
account so you can restore after a lost or replaced phone. Only the latest backup is kept. You can turn it off.

**OpenStreetMap, through a public Overpass server.** For speed limits, during any recorded drive, unless you turn off
Look up limits while driving (it is on by default). For signs, lanes and junctions, only while navigating and only if you
turn on Enhanced road guidance. The app asks for the roads in a map area: an area about 5 km across for speed limits, and
areas a few kilometres across around the car for signs, lanes and junctions. Sent to one server, overpass.private.coffee. Requests name the app
and its version and link to the MyDrive support page. Not sent: your route, destination, exact position, identity, vehicle, times or the
drives you recorded. The operator of that server can see your phone's IP address, as with any web request. In the current
version these lookups are switched off and no request is made to OpenStreetMap; this paragraph describes what happens once
they are turned on, and this policy will say so when they are.

**NHTSA and fueleconomy.gov.** When you decode a VIN or look up safety ratings, recalls or fuel economy, and for a weekly
recall check if you turn that on. Sent: the VIN, or the make, model and year you entered. Not your name, location or trips.

**A server you run yourself.** If you connect your own Traccar server or your own MyDrive sync server, the app talks to the
address you entered and nothing else. Nothing is sent until you set one up. With your own MyDrive server you can also connect a
car through Smartcar: Smartcar's sign-in page opens in a private browser window, your carmaker sign-in goes to Smartcar (never
to MyDrive), and the car's readings go from Smartcar to your server.

Links to carmakers' owner sites and to NHTSA open in Safari. Those sites have their own policies.

## Permissions

- Location: to record drives, save where you parked, navigate and, if you turn on Personal Timeline, record stays.
- Motion and fitness: to tell driving apart from walking and to confirm when a drive has ended.
- Microphone and speech recognition: only while you tap the microphone in destination search.
- Camera: to read a VIN and scan receipts and vehicle documents. Scans stay on the iPhone.
- Bluetooth and Nearby Interaction: to connect to an OBD-II adapter or a finding accessory you add to a vehicle.
- Health (optional): step count, walking distance, flights climbed and workouts, if you turn on Mobility & Wellness.
- Face ID: to lock your trips and locations, if you turn that on.
- Notifications and alarms: reminders, alerts and the parking-meter alarm you turn on.

Each can be refused or changed in iOS Settings; the parts of the app that need one say so. The Apple Watch app uses the
watch's location once, when you open Find My Car.

## Children

MyDrive is made for drivers and is not directed at children.

## Changes and questions

If this policy changes, the new version is published at https://reddyapps.app/apps/mydrive/privacy with its date.
Questions: email contact@reddyapps.app, or open an issue in this repository.

Last updated: 25 December 2026

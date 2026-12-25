# MyDrive

MyDrive is an iPhone app for keeping a record of your own driving: trips, fuel and service, parking, and turn-by-turn
navigation built on Apple Maps. It is a small independent project and is still in development.

This repository is the public home for questions, problem reports and the privacy policy. The app's source code is not
published here.

## Getting in touch

MyDrive's official pages are at [reddyapps.app/apps/mydrive](https://reddyapps.app/apps/mydrive). The first place for help
is the [support page](https://reddyapps.app/apps/mydrive/support), which has the support email (support@reddyapps.app).
You can also open an issue here. Both are read and answered.

- [Support](https://reddyapps.app/apps/mydrive/support)
- [Report a problem or ask a question](../../issues/new/choose)
- [Privacy policy](https://reddyapps.app/apps/mydrive/privacy)
- [Guide](https://reddyapps.app/apps/mydrive/guide)
- [Maps, OpenStreetMap data and its limits](MAP-DATA.md)

Please don't post your home address, exact locations, trip exports, VINs or screenshots that show them. If a report needs
something like that, say so in the issue and we'll find another way.

## For OpenStreetMap and Overpass operators

MyDrive can show supplementary road information from OpenStreetMap: speed limits during drives, and signals, stop and
yield signs, toll booths, lanes and junction details during navigation. In the current version this is switched off and
the app sends nothing to OpenStreetMap or any Overpass server. When it is turned on, requests come from the app on the
user's phone and identify themselves with a User-Agent of the form
`MyDrive-iOS/<version> (+https://reddyapps.app/apps/mydrive/support)`. If MyDrive's traffic ever causes you trouble, email
contact@reddyapps.app or open an issue here.

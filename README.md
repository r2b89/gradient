# Gradient

Gradient is an indoor cycling app for Android ([Google Play](https://play.google.com/store/apps/details?id=app.gradientcycling)). It talks to your smart trainer
and sensors over Bluetooth, sets the resistance for workouts and routes, and records your rides.

This repo is the web side of it: a few small tools that run in the browser and make the files the
app uses. They're plain HTML files with no build step and no backend.

## The tools

### Landing page (`index.html`)

The home page that presents the app, with screenshots in `images/` (from the app's Play Store graphics; `phone-road.png` and `tablet-road.png`, the 3D road in its 16-bit look, are frames the trainer renders offscreen with
`--raw --page 8`, e.g. `--workout alpe-dhuez.csv --minutes 6 --size 540x960` with `camera = chase` in a `--config` file; `browser-road.png` is the demo of `ride.html` in a 1600 x 900 window).
The Google Play buttons go to the store listing.
Every page links `site.css`: the dark palette, the header (logo, page title, pages) and the buttons.

### Ride in the browser, beta (`ride.html`, `ride/`)

The app itself: its C code and display compiled to WebAssembly and drawn with WebGL 2. Web Bluetooth connects the
sensors, so it needs Chrome or Edge on a computer or Chrome on Android; elsewhere (Safari, Firefox, iPhone, iPad) only
the demo, a made-up ride, runs. Sensors are picked one by one in the browser's dialog, the page has to stay in front, and
settings, workouts, rides and arcade results live in the browser (IndexedDB): the page says so before starting. Tested with simulated
sensors and ridden with a real trainer; most models are untried.

`ride/` is built, not written here: in the app's repository, `player/examples/trainer/web/build.sh --site <this
folder>/ride`. Rebuild it when the app changes.

### Route builder (`route-builder.html`)

Click on the map to drop waypoints, and the route follows the roads (BRouter does the routing, with
a few bike profiles to pick from) or goes in straight lines. You can also import a GPX you already
have. Elevation comes from Open-Meteo. Raw map elevation is noisy, so the builder smooths it and caps
the grade, so a 6% road doesn't come out as a jumble of 2% and 14% bits.

Then you export it:

- **CSV** for the Gradient app. You can bundle darkened map tiles of the area into the file, so the
  app's map page has something to show without internet access.
- **GPX** for pretty much anything else: Garmin Edge, Wahoo ELEMNT, Hammerhead Karoo, Bryton,
  or Strava / Komoot / RideWithGPS. It's a normal GPX 1.1 track with elevation, so you can plan a
  ride here and take it outside on your bike computer too.

It also estimates how long the route will take at a given steady power, using your weight, rolling
resistance and air drag. The little "i" buttons next to those fields explain what values to use.

### Workout builder (`workout-builder.html`)

Build structured workouts out of steps at a set power or heart rate: intervals, ladders, or one of
the templates. The trainer holds the power in ERG mode, so you don't shift. It exports a CSV for the app.

### Rides (`rides.html`)

Drop in the FIT files the app records and you get the numbers, graphs, time in zones, best efforts
and laps, plus a weekly history. The files are read in your browser and stay there. Rides recorded by
`ride.html` in the same browser are picked up from its storage (IndexedDB `/gradient`) without a download, and
☰ → Analyse on the Rides page there saves the ride so far and opens it here.

### Privacy (`privacy.html`)

The privacy policy for the app and these tools.

## Search engines

`robots.txt` points to `sitemap.xml`, which lists every page: add new pages there and update their
`lastmod` when they change. Each page has its title, description, canonical URL, Open Graph tags and
structured data (JSON-LD) in its `<head>`. `404.html` is GitHub Pages' page for missing addresses.

## Running it

There's nothing to install. You can open the HTML files directly, or serve the folder:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. To put it online, any static hosting will do (GitHub Pages,
Netlify, etc.): just upload the files.

The only outside dependency is Leaflet, loaded from cdnjs.

## Your data

There are no accounts, analytics or cookies, and I don't run any servers. Everything you make is
saved in your browser's local storage. The workout builder and the Rides page don't send anything
anywhere. The route builder has to talk to a few public services to work: OpenStreetMap /
OpenTopoMap for the map, BRouter for routing, Open-Meteo for elevation and Nominatim for place
search. They get your waypoints and searches, nothing else. There's more detail in `privacy.html`.

## Credits

Map data © OpenStreetMap contributors. Thanks to the people behind BRouter, Open-Meteo, OpenTopoMap
and Leaflet, which do most of the hard work here.

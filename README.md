# Vilnius ant ratų: destination displays and trolleybuses

The destination signs of Vilnius buses and trolleybuses on one web page, with seven trolleybuses in 3D. Type any text and the signs show it.

Open [vilnius.oftjoy.com](https://vilnius.oftjoy.com), or download `index.html` and open it in a browser. It works offline.

## What you can do

- Search for a route by number or stop, or type a number and a destination. Every sign shows it, on the page and on the 3D trolleybuses.
- Send the vehicle back to the depot. The signs show GRĮŽTA Į PARKĄ and the street of the depot.
- Turn a trolleybus, raise or lower its poles, or switch to a line drawing.
- Switch on the headlights, the turn signals, the hazard lights, the brake lights or the lights inside.
- See the route colours: red for trolleybuses, blue for buses, green for fast G buses, yellow on black for night buses. The digit of a night route can be level or raised: N1 or N¹.
- Edit one sign at a time: front, side, rear and inside. The older signs and one Prague tram are there too.
- Make a one-minute music video of any route.

## Trolleybuses

| Model | Files |
| --- | --- |
| Škoda 9Tr | [models/9tr](models/9tr) |
| Škoda 14Tr | [models/14tr](models/14tr) |
| Škoda 15Tr | [models/15tr](models/15tr) |
| Solaris Trollino II 15 AC | [models/trollino15](models/trollino15) |
| Škoda 32Tr SOR | [models/32tr](models/32tr) |
| Solaris Trollino IV 12 Škoda | [models/trollino12](models/trollino12) |
| Solaris Trollino IV 18 Medcom | [models/trollino18](models/trollino18) |

Each folder has line drawings (SVG) from the front, back, left, right and top, and a coloured 3D model (GLB) that opens in Blender. Every file comes twice: with the poles on the wires and with the poles down.

## Music videos

The page writes the music from the route. The route number sets the tempo and the key, and each stop plays one note. There are two styles:

- On the wires: the trolleybuses drive the route in 3D, and their signs change on the way. [Watch route 7](videos/route-7-on-the-wires.mp4). Trolleybus routes only.
- Dots: the signs fill the screen. [Watch route 7](videos/route-7-dots.mp4)

To make your own, press "Make a video", then "Download MP4". It needs a current version of Chrome, Edge or Safari.

## How accurate it is

The rows and columns of dots were counted on photos, and many letters are copied dot for dot. Letters that no photo showed are drawn to match. Press "Notes" under a sign to see what is measured and what is a guess.

Each trolleybus is drawn over photos of the same model and scaled to its published length. The 3D models use the same measurements. Small parts, such as the equipment on the roof, are simplified. The rear number sign of the Škoda 32Tr is placed from a photo of the same model in Pardubice. The Škoda 9Tr is car 1387, the last one in Vilnius. The yellow numbers of the night routes are not checked on a photo. GRĮŽTA Į PARKĄ is copied from a photo of the newest front sign. On the other signs and screens its layout is a guess.

Routes and stops come from [stops.lt](https://www.stops.lt/vilnius/), December 2026. The arrival times on the 2026 screen are samples.

This is an unofficial project. The City of Vilnius, its transport authority JUDU and the operators are not involved.

## License

The code is under the [MIT License](LICENSE). It does not cover the JUDU and Vilnius logos, which belong to their owners, or the embedded [Montserrat](https://github.com/JulietaUla/Montserrat) font, which is under the SIL Open Font License 1.1.

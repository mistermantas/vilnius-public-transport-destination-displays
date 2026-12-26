# Vilnius ant ratų: destination displays and trolleybuses

The destination signs of Vilnius buses and trolleybuses on one web page, with seven trolleybuses in 3D. Type any text and the signs show it.

Open [vilnius.oftjoy.com](https://vilnius.oftjoy.com), or download `index.html` and open it in a browser. It works offline.

## What you can do

- Search for a route by number or stop, or type a number and a destination. Every sign shows it, on the page and on the 3D trolleybuses.
- Send the vehicle back to the depot. Pick one of the 176 trips from the timetable, such as Karoliniškės → Viršuliškių TD. Each sign shows its own depot text, and the inside screens show every stop.
- Turn a trolleybus, raise or lower its poles, or switch to a line drawing.
- Switch on the headlights, the turn signals, the hazard lights, the brake lights or the lights inside.
- See the route colours: red for trolleybuses, blue for buses, green for fast G buses, yellow on black for night buses. The digit of a night route can be level or raised: N1 or N¹.
- Edit one sign at a time: front, side, rear and inside. The older signs are there too.
- Make a one-minute music video of any route.
- Play the tracklist: 16 tracks named after trolleybus routes, each with its own trolleybus and sign.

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

## Tracklist

[Vilnius ant ratų](https://vilnius.oftjoy.com/#tracks) has 16 tracks, all made by oft joy. The music on the page is a demo that the browser writes itself. The bars and the sign share the full width of the window, and the bars use the same dots as the sign of that trolleybus. The shape of the panel and the falling peak dots come from the Winamp spectrum analyzer. The sign takes turns between the destination, the title of the track, the texts that the real sign can show, and the name of the album. The old Škodas have a painted board, so their bars are painted too.

To change a track, edit `TRACKS` in `index.html`: its title, trolleybus, tempo, chords, drums and tune are written there as text.

## Display technology

| Sign or screen | Technology |
| --- | --- |
| Škoda 32Tr SOR, Solaris Trollino IV 12, many regular buses | White LED, 160 × 19 on the front and side. The tender asks for one SMD LED per dot and a rear sign of at least 32 × 19. |
| Solaris Trollino IV 18, electric MAN | Colour LED block for the number, white LED block for the text. The 2025 tender asks for at least 32 × 19 and 144 × 24 dots. |
| Solaris Trollino II 15 AC | Yellow flip-dots with lights outside, 128 × 8 red dots inside |
| Older VVT buses | Orange LED or yellow flip-dots |
| Transrevis Isuzu Citibus | Orange LED, 144 × 16 |
| Transrevis Scania Citywide | Orange LED, 128 × 16 |
| Inside screens, 2018 | LCD. A 2018 tender draft asks for at least 18 inches. |
| Inside screens, 2022 | Two LCD screens. The tender asks for at least 28 inches, 1900 × 500 pixels and 600 nits. |
| Inside screens, 2026 | LCD. The 2025 tender asks for five screens of at least 29 inches, 1920 × 610 pixels and 500 nits. |

The author of this project names Mobitec, a Luminator brand, as the maker of all the Vilnius signs. VVT, the city's bus and trolleybus company, confirms the Mobitec system in its [2022 trolleybus tender](https://www.vilniausviesasistransportas.lt/uploads/pirkimai/Technin%C4%97%20specifikacija_troleibusai%20su%20autonomine%20eiga.pdf): the new signs and screens must work with it. The [2018 tender draft](https://www.vilniausviesasistransportas.lt/viesiejiPirkimai/specifikaciju_projektai/20180831_Nauji%20%C5%BEemagrind%C5%BEiai%20elektra%20varomi%20miesto%20tipo%20autobusai%20%285%20vnt%29__TS%20PROJEKTAS_VIE%C5%A0INTI.pdf) covers electric buses. The [2025 tender for articulated electric buses](https://viesiejipirkimai.lt/epps/cft/prepareViewCfTWS.do?resourceId=3956421) names the Mobitec system again, together with the LCD screens in the vehicles bought in 2018–2020. That it is the tender for the MAN buses is our reading of the dates and the vehicle type. We found no public document that names the maker of the older signs, the Transrevis signs or the newest colour signs.

## How accurate it is

The rows and columns of dots were counted on photos, and many letters are copied dot for dot. Letters that no photo showed are drawn to match. Press "Notes" under a sign to see what is measured and what is a guess.

Each trolleybus is drawn over photos of the same model and scaled to its published length. The 3D models use the same measurements. Small parts, such as the equipment on the roof, are simplified. The rear number sign of the Škoda 32Tr is placed from a photo of the same model in Pardubice. The Škoda 9Tr is car 1387, the last one in Vilnius. The yellow numbers of the night routes are not checked on a photo. GRĮŽTA Į PARKĄ is copied from a photo of the newest front sign. On the other signs the layout of the depot text is a guess.

Routes, stops and trips to the depot come from [stops.lt](https://www.stops.lt/vilnius/), December 2026. The arrival times on the 2026 screen are samples.

This is an unofficial project. The City of Vilnius, its transport authority JUDU and the operators are not involved.

## License

The code is under the [MIT License](LICENSE). It does not cover the JUDU and Vilnius logos, which belong to their owners, or the embedded [Montserrat](https://github.com/JulietaUla/Montserrat) font, which is under the SIL Open Font License 1.1.

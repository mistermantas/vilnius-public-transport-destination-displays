# Vilnius ant ratų: destination displays and trolleybuses

An album website about Vilnius buses and trolleybuses. Write on their destination signs, turn seven trolleybuses in 3D, visit the museum and play 17 tracks by oft joy.

Open [vilnius.oftjoy.com](https://vilnius.oftjoy.com), or download `index.html` and open it in a browser. It works offline.

## The rooms

The site is one file with nine rooms. The line of stops at the top takes you between six of them. Wallpapers, EGOTRIP and VAR open from Home or Tracks.

| Room | What is there |
| --- | --- |
| Home | A trolleybus drives in for each track. Below it, one block for every other room, and one for the oral history project about Soviet Vilnius along route 7: [videos](https://www.youtube.com/playlist?list=PLRmOJhHv-PXlHxSj6vezhFELXQD-sOae2) and [article](https://edukamentas.lt/wiki/istorija/sovietinis-vilnius), both in Lithuanian. |
| [Signs](https://vilnius.oftjoy.com/#signs) | Every sign and inside screen |
| [Models](https://vilnius.oftjoy.com/#models) | Seven trolleybuses in 3D or as line drawings |
| [Museum](https://vilnius.oftjoy.com/#museum) | What Vilnius runs and what it paid, shown on the signs themselves, with the inside screens and dashboards |
| [Tracks](https://vilnius.oftjoy.com/#tracks) | The tracklist and its player |
| [Wallpapers](https://vilnius.oftjoy.com/#wallpapers) | Lock screens, Mac wallpapers, covers, stories, posters and shirt prints to change and download |
| [EGOTRIP](https://vilnius.oftjoy.com/#egotrip) | The logo of the last track: the original, the 3D one and five fast versions, as SVG files to download |
| [VAR](https://vilnius.oftjoy.com/#var) | The album title in different fonts on the same cover, with room to try your own font files |
| [oft joy](https://vilnius.oftjoy.com/#oftjoy) | The artist. More to come. |

The sources are behind the "Sources" button at the bottom of the page.

## What you can do

- Search for a route by number or stop, or type a number and a destination. Every sign shows it, on the page and on the 3D trolleybuses.
- Send the vehicle back to the depot. Pick one of the 176 trips from the timetable, such as Karoliniškės → Viršuliškių TD. Each sign shows its own depot text, and the inside screens show every stop.
- Turn a trolleybus, raise or lower its poles, or switch to a line drawing.
- Switch on the headlights, the turn signals, the hazard lights, the brake lights or the lights inside. At night the orange lamps along the sides are lit too.
- See the route colours: red for trolleybuses, blue for buses, green for fast G buses, yellow on black for night buses. The digit of a night route can be level or raised: N1 or N¹.
- Edit one sign at a time: front, side, rear and inside. The older signs are there too.
- Make a one-minute music video of any route.
- Make a wallpaper: a trolleybus at night, a wall of LEDs, a route on the map, a number, the title, place names, an inside screen or the EGOTRIP logo. Drag it, change the colour and download a PNG. The drawn designs also come as SVG. The phone preview shows a clock and notifications, and neither is in the file.
- Play the tracklist: 16 tracks named after trolleybus routes, each with its own trolleybus and sign, and EGOTRIP with a 3D logo.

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

[Vilnius ant ratų](https://vilnius.oftjoy.com/#tracks) has 17 tracks, all made by oft joy. The music on the page is a demo that the browser writes itself. The bars use the same dots as the sign of that trolleybus. The sign takes turns between the destination, the texts that the real sign can show, and the name of the album. The old Škodas have a painted board, so their bars are painted too.

The last track, EGOTRIP, has no route and no sign. Its logo is an SVG outline that the page turns into 3D letters with WebGL. It has solid white bars and a progress line that stays visible. The logo takes turns with a line of text: oft joy and the name of the song, which is `song` in `TRACKS`. Until it has its own song, it plays the demo of track 19.

Keys: Space pauses, the left and right arrows move 5 seconds, the up and down arrows change the volume, M mutes, and Cmd or Ctrl with `>` or `<` changes the track.

For full screen, use the button in the player, press F or double-click. Safari on iPhone does not allow this for web pages. There, add the page to the Home Screen and open it from the icon.

To play your own music, press the note button in the player or drop audio files on it. MP3, WAV, M4A, FLAC and Ogg work in current browsers. The first file replaces the music of the open track, and more files go to the tracks after it. The files stay in your browser and are gone after a reload.

To change a demo, edit `TRACKS` in `index.html`: its title, trolleybus, tempo, chords, drums and tune are written there as text. To replace a demo with a finished song, put the file in `tracks/` and add its name to the track, such as `file:'tracks/7.mp3'`. The page must run from a web server for this. If the file is missing, the demo plays. On Cloudflare Pages, each file must be 25 MB or smaller, so use MP3 or M4A for full songs.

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

## Prices and makers

All prices are without VAT.

| Vehicle | Maker | Bought | Price each | Contract |
| --- | --- | --- | --- | --- |
| Škoda 32Tr SOR | Škoda Electric, body by SOR, Czech Republic | 91 | €574,990 | [€52,324,090, 2023](https://ecepp.ebrd.com/delta/viewNotice.html?displayNoticeId=26596670) |
| Solaris Trollino IV 18 | Solaris, Poland; motor drive by [Medcom, Poland](https://magyarbusz.info/en/2026/08/28/the-first-trollino-18-is-complete-with-vilniuss-full-trolleybus-fleet-renewal-in-the-home-stretch/) | 81 | €768,668 | [€62,262,122, 2025](https://ecepp.ebrd.com/delta/viewNotice.html?displayNoticeId=39653007) |
| Solaris Trollino IV 12 | Solaris, Poland; motor drive by Škoda | 41 | €386,000 | [€15,826,000, announced 2018](https://ted.europa.eu/en/notice/-/detail/35954-2018) |
| MAN Lion's City 12 E | MAN, Germany | 84 | €580,456 | [€48,758,304, 2026](https://ted.europa.eu/en/notice/-/detail/266651-2026) |
| MAN Lion's City 18 E | MAN, Germany | 28 | €750,697 | [€21,019,516, 2026](https://ted.europa.eu/en/notice/-/detail/268947-2026) |
| Solaris Urbino IV 12 and 18 | Solaris, Poland | 100 + 50 | €269,911 on average | [€40,486,715, announced 2018](https://ted.europa.eu/en/notice/-/detail/42888-2018) |
| MAN Lion's City G CNG | MAN, Germany | 50 | €319,980 | [€15,999,000, 2019](https://ted.europa.eu/en/notice/-/detail/338514-2019) |
| Karsan Jest Electric | Karsan, Turkey | 5 | €284,745 | [€1,423,725, 2019](https://ted.europa.eu/en/notice/-/detail/135099-2019) |
| Isuzu Novo Citi Life | Anadolu Isuzu, Turkey | 10 | €163,300 | [€1,633,000, 2019](https://ted.europa.eu/en/notice/-/detail/142576-2019) |
| Isuzu Citibus | Anadolu Isuzu, Turkey | 52 | about €130,800 | [€6.8 million](https://www.emta.com/news/news-about-public-transport-in-vilnius/) |
| Scania Citywide LF | Scania, Sweden | 50 | over €200,000 | [over €10 million](https://www.emta.com/news/news-about-public-transport-in-vilnius/) |

The MAN prices leave out €5,005,000 and €2,200,000 that the notices add on top of the contract prices. We read those sums as a reserve for repairs outside the warranty. The 18 E and 12 E prices include five years of maintenance.

We found no price for the Trollino II 15 AC, the Škoda 9Tr, 14Tr and 15Tr, or the buses bought used.

| Part | Maker | Price each | Source |
| --- | --- | --- | --- |
| Front sign, 160 × 19, used | Mobitec, Sweden, [owned by Luminator, USA](https://www.busnews.com.au/luminator-acquires-mobitec/) | €119–181 | [Autoline](https://autoline.info/-/sale/other-cabin-parts/bus/Mobitec--25051016525752829900) |
| Front sign with controller, new, for Varėna's buses | Hanover Displays, UK | €1,410 | [Contract, 2026](https://viespirkiai.org/sutartis/2007941599) |
| Inside screen, 18.5 inches, Trollino IV 12 | sold by Solaris | €3,200 | [Price list, 2026](https://viespirkiai.org/sutartis/2008109798) |
| Dashboard screen, Trollino IV 12 | Continental, Germany | €1,341 | [Price list, 2026](https://viespirkiai.org/sutartis/2008109798) |
| Dashboard screen, Trollino II 15 AC | Continental, Germany | €1,460.70 | [Price list, 2025](https://viespirkiai.org/sutartis/2007673957) |
| Dashboard, older MAN Lion's City | MAN, Germany | €1,940.51 | [Price list, 2026](https://viespirkiai.org/sutartis/2008185468) |
| Dashboard, Castrosua | Iveco, Italy | €3,846.90 | [Price list, 2024](https://viespirkiai.org/sutartis/2007374334) |

VVT's price lists do not name Continental. The 15 AC part, 1501-201-020, is [sold as a Continental D-MUX32M](https://autoline.info/-/sale/dashboards/bus/SOLARIS-CONTINENTAL-Urbino-01-99---24110414195168149700), and the Trollino IV 12 part is listed as a D-MUX, the name of the same Continental display. That the 18.5-inch monitor is the passenger screen is our reading of its size. The signs, inside screens and dashboards of the Škoda 32Tr, Trollino IV 18 and electric MAN have no separate public price: each is part of the vehicle price.

## How accurate it is

The rows and columns of dots were counted on photos, and many letters are copied dot for dot. Letters that no photo showed are drawn to match. Press "Notes" under a sign to see what is measured and what is a guess.

Each trolleybus is drawn over photos of the same model and scaled to its published length. The 3D models use the same measurements. Small parts, such as the equipment on the roof, are simplified. The rear number sign of the Škoda 32Tr is placed from a photo of the same model in Pardubice. The Škoda 9Tr is car 1387, the last one in Vilnius. The yellow numbers of the night routes are not checked on a photo. GRĮŽTA Į PARKĄ is copied from a photo of the newest front sign. On the other signs the layout of the depot text is a guess.

Routes, stops and trips to the depot come from [stops.lt](https://www.stops.lt/vilnius/), December 2026. The arrival times on the 2026 screen are samples.

This is an unofficial project. The City of Vilnius, its transport authority JUDU and the operators are not involved.

## Fonts

The [fonts](fonts) folder holds the free fonts of the VAR room, each with its own open licence (SIL OFL). Alphazet by [Type Forward](https://typeforward.com) is not in it: its licence allows graphics, but not sharing the file. Satoshi by Indian Type Foundry is not in it either. It is free to use, but its licence (ITF Free Font License) is not open, so the page holds only the drawn title.

## Map

The map of Vilnius in the Wallpapers room is made from [OpenStreetMap](https://www.openstreetmap.org/copyright) data, © OpenStreetMap contributors, under the Open Database License. Every map wallpaper has this credit in small letters at the bottom. Keep it when you share or print one.

## License

The code is under the [MIT License](LICENSE). It does not cover the JUDU and Vilnius logos, which belong to their owners, or the embedded [Montserrat](https://github.com/JulietaUla/Montserrat) font, which is under the SIL Open Font License 1.1.

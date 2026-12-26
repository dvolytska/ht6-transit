# HT6 Transit: ride the weekend, find your photos

🏆 **1st place at the [Hack The 6ix Design Sprint](https://luma.com/supportthe6ix)** (Support the 6ix, Toronto, 5 Dec 2026)

**Live prototype: [dvolytska.github.io/ht6-transit](https://dvolytska.github.io/ht6-transit/)**

![The HT6 Transit system map, with Saturday's Line 2 highlighted](docs/screenshots/map.jpg)

## The problem

After a hackathon, the photos end up everywhere: a shared Drive folder, a group chat, a photographer's laptop, someone's camera roll. A big event can produce thousands of shots across a whole weekend. Finding the one of *your* team at *your* demo means scrolling through all of them, and most people give up before they get there.

Event photos already have the most useful piece of information built in: the time they were taken. The schedule says what was happening at that time. Put the two together and every photo knows where it belongs.

## The idea

HT6 Transit treats the weekend like Toronto's subway. Each day is a line, each event is a stop, and photos drop into the right stop by when they were taken.

- **Line 1, Friday:** Platform, check-in, doors open, Main Stage, team up, hacking begins
- **Line 2, Saturday:** breakfast, workshops, lunch, dinner
- **Line 3, Sunday:** breakfast, hacking ends, demos, Main Stage, ride home, last train

Main Stage is the interchange where Friday and Sunday cross, and the two **Midnight Junctions** are where one day transfers to the next.

## What it does

- **System map:** hover a line to highlight that day, click it to ride it. A service advisory flags schedule changes, like the opening moving to 7:30 PM, and explains that those photos were re-sorted.
- **Line pages:** every stop on the day, each with its photos. A stop strip stays pinned at the top as you scroll, and filters show only your saved photos or your own uploads. At the end of the line, a banner lets you transfer to the next day.
- **Stop pages and viewer:** the full photo grid for one stop, a full-screen viewer that keeps each photo's real shape, and multi-select to download or share several at once.
- **Upload:** drop in your camera roll and the photos sort themselves into stops. Anything taken outside the weekend is flagged as "off the line" instead of landing in the wrong place. You can remove photos, add more, and add your name for the photo credit, with no account needed.
- **My shares:** every link you've shared is a transfer ticket with a QR code, so you can copy it again, show the code, or stop sharing.
- **Saved:** the photos you've hearted, grouped by stop.

| | |
| --- | --- |
| ![A line page with the stop strip and photo sections](docs/screenshots/line.jpg) | ![The full-screen photo viewer](docs/screenshots/viewer.jpg) |
| ![Upload review: photos sorted along the line, with an upload ticket](docs/screenshots/upload.jpg) | ![My shares: shared links as transfer tickets with QR codes](docs/screenshots/shares.jpg) |

## Try it

Open **[dvolytska.github.io/ht6-transit](https://dvolytska.github.io/ht6-transit/)**.

1. Hover over a line on the map, then click it to ride that day.
2. Click any photo to open it, use the arrow keys to move through the stop, and tap the heart to save it.
3. Go to **Upload** and pick **Try with sample photos**, or drop in your own. Your photos only stay in your browser.
4. Open **My shares** to see the transfer tickets.

Photo counts, names and shares are sample data, so everything resets when you reload.

## Design approach

- **The TTC as the design language:** black signage bars, line colours for each day, the Jost typeface in the spirit of subway signs, round line badges, interchange stations and Lake Ontario at the bottom of the map. If you've ridden the subway, you already know how to read it.
- **The photos are the point:** large tiles and real photos everywhere. A photo never sits next to a copy of itself, and only high-resolution shots go in the big tiles.
- **Back goes where you came from:** the back link names the page you actually came from. Stepping between stops or days doesn't pile up history, so one Back always gets you out.
- **Hard to do the wrong thing:** off-the-line photos are held back instead of uploaded to the wrong stop, and stopping a share can be undone.
- **Accessible as drawn:** real buttons and links, keyboard support for the map and the viewer, visible focus, and labels for screen readers.
- **Iterated in code, fast:** each screen started as a mockup, then went through quick rounds of changes in the live prototype. The upload review drew on upload flows from apps like Airbnb, Zillow and Turo (via Mobbin).

## How it's built

| Part | What it uses |
| --- | --- |
| Front end | One static HTML page with plain CSS and JavaScript, no framework and no build step |
| Map | Hand-drawn SVG with 45° lines, interchanges and a hover-friendly hit area on each line |
| Photos | Hack The 6ix event photos in `img/ht6`, used as placeholders |
| Hosting | GitHub Pages |

To run it locally, open `index.html` in a browser, or serve the folder with any static server.

## About

Designed and built by Daryna Volytska in one afternoon at the Hack The 6ix Design Sprint, a hands-on design challenge hosted by Hack The 6ix as part of Support the 6ix, where it won 1st place. I used Claude Code to develop the idea and build it in code for faster prototyping.

Photos are from Hack The 6ix and are placeholders for this prototype.

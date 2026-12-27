# Bouncing Line

![A silver line that has bounced around a classroom until it became a web](preview.png)

When I was a kid and bored in class, I used to imagine a line. It started at one point, went in one direction, and bounced off everything in the classroom until it made a web around the room.

This is that line.

## Try it

**[bouncing-line.vercel.app](https://bouncing-line.vercel.app)**

Or open `index.html` in a browser. There is nothing to install, but it needs an internet connection to load Three.js.

- **Left click** a surface to place the start, **left drag** to aim, let go to send it.
- **Right drag** to look around, **scroll** to zoom. On a phone: tap, then drag to aim.
- **Crooked** straightens the room. In a perfectly tidy room the line can only travel in 8 directions, so the web turns into a grid.
- **Edit room** lets you add, move and delete furniture while the web redraws.
- **Copy link** saves the exact web and room in the address.

When the page opens, the clock on the wall sends the first line. The minute hand aims it, so every minute has its own web.

## How it works

Everything is in `index.html`. Each bounce casts a ray from the last hit, finds the nearest surface and reflects off it. Positions are rounded before the line is traced, so a shared link should draw the same web in every browser.

Open `index.html#test` to run the self-check. It sends random lines through tidy, half crooked and crooked rooms and reports any line that escapes, gets stuck, or changes when it is reopened from a link.

## What is next

An experiment: how far does one chair have to move before the whole web changes? The code, data and answer will go in this repo.

## Credits

The idea is mine, and I built it with Claude Code. The 3D drawing uses [Three.js](https://threejs.org).

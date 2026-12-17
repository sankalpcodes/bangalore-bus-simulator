# bangalore-bus-simulator
Experience Bengaluru traffic from the driver's seat of a BMTC bus. Navigate HSR Layout, Koramangala and Indiranagar, dodge autos, pick up passengers and explore the city in this browser-based 3D driving simulator.
# Namma Bus Simulator

Drive a BMTC-inspired bus through Bengaluru in a browser. Start in HSR Layout, pick up passengers on the K-3 corridor, or head towards Indiranagar on your own schedule.

## First drive

1. Open `index.html` in a modern browser. No installation, package manager or build step is needed.
2. At CPWD Quarters, press **Space** or tap **Doors**. Wait for passengers to board before accelerating.
3. Follow the **gold line** for the next stop, or turn onto a side street. Stops are optional.
4. Press **H** or tap **Horn** to ask nearby drivers to make room. They can move aside when there’s a gap.
5. Open **Pause** to change neighbourhoods, adjust the city volume or check your distance and passenger count.

On a phone, turn the screen to landscape for a wider view. Tap the camera button to cycle through cab, chase and aerial views. Tap the map to expand it and tap again to resume.

## Explore Bengaluru

**Gold route · K-3 segment**

CPWD Quarters → NIFT College → KEB 17th Cross → Jnana Srusti School → BDA Complex → 14th Main → Jakkasandra → Koramangala 1st Block

**Cyan route · Free drive**

Continue from Koramangala through Ejipura and Domlur to Indiranagar. Look for the elevated metro near CMH Road. This stretch is a separate in-game drive.

You can start directly in HSR Layout, Koramangala, Ejipura, Domlur, Indiranagar or CMH Road. Watch for Kannada and English signs, yellow-and-green autos and the different bus liveries.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Accelerate | W or ↑ | Hold Go |
| Brake, then reverse | S or ↓ | Hold Brake |
| Steer | A / D or ← / → | Hold left or right |
| Handbrake | Shift | Handbrake |
| Open or close doors | Space | Doors |
| Sound the horn | H | Horn |
| Change camera | C | Camera button |
| Expand or close map | M | Tap map |
| Pause or resume | P or Esc | Pause or Resume |
| Get unstuck | R | Pause → Return to road |

## Running and hosting

The game is a single HTML file with embedded JavaScript, CSS and ambient audio. It uses WebGL with a Canvas 2D fallback. Sound starts after interaction. The player’s horn tries to load a recording from Wikimedia Commons and uses a synthesized sound if the recording is unavailable.

To publish with [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), put `index.html` at the repository root. Under **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/ (root)**, then save. Once the deployment finishes, select **Visit site**.

## Feedback

When reporting a bug, include the device, browser, camera view, nearest landmark and steps to reproduce it. For a visual issue, a screenshot helps.

## Credits and scope

This independent game is inspired by Bengaluru’s public transport. It is unaffiliated with BMTC and the brands depicted. The street grid, area boundaries, distances and billboard locations are stylised. Use a transit service for real travel directions.

- [K-3 stop sequence](https://buspe.app/bengaluru/routes/k-3)
- [Car Horn.wav](https://commons.wikimedia.org/wiki/File:Car_Horn.wav) on Wikimedia Commons, CC0
- Ambient mix includes Traffic, Lobby Conversation and Busy Station from Apple’s iLife Sound Effects collection.

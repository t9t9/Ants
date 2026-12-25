# Ants

A photorealistic giant forest, seen from the height of an ant, with a nest to explore underneath it. You walk as one ant: over pebbles and pine needles, up tree trunks, along a birch log across a pond, and down into tunnels where the colony lives. Everything is drawn in real time in your browser with WebGPU. It has keyboard and mouse controls on a computer and touch controls on phones and tablets.

**[Run it in your browser](https://t9t9.github.io/Ants/)** · [Original-quality 30-second video](https://t9t9.github.io/Ants/media/ants_tour_30s.mp4) · [Download the full 4K version](https://github.com/t9t9/Ants/releases/latest) · [Screenshots](#screenshots)

[![A tour of the forest and the nest](media/preview.webp)](https://t9t9.github.io/Ants/media/ants_tour_30s.mp4)

## Run it

**Online:** open [t9t9.github.io/Ants](https://t9t9.github.io/Ants/). The first visit downloads about 460 MB, so give it a minute or more on a slow connection. The soil, bark and wood textures are 2048 px here, to fit the size limit of GitHub Pages.

**On a phone or tablet:** open the same address. A lighter version with touch controls starts by itself. It downloads about 110 MB, so use Wi-Fi.

**Offline, full quality:** download `Ants-full-4K.zip` (about 1 GB) from [Releases](https://github.com/t9t9/Ants/releases/latest), unzip it and double-click `index.html`. It needs no server, installation or internet connection. The soil, bark and wood textures are 4096 px.

**What you need on a computer:** a recent desktop version of Chrome or Edge, and a dedicated graphics card that supports WebGPU. It has been tested in Chrome on Windows. Safari and Firefox have not been tested. If it runs slowly, open **Settings** and lower the resolution.

**What you need on a phone or tablet:** a recent model and a browser with WebGPU, such as the latest Chrome on Android or Safari on iOS 26. The mobile version has been tested only in Chrome on a PC set up to act like a phone, not on real phones, so its speed and memory use there are unknown. It lowers the resolution and detail by itself when it runs slowly.

## Controls

### Keyboard and mouse

| Key | Action |
| --- | --- |
| 1 – 9 | Jump to a place |
| Enter | Walk from here |
| W A S D or arrow keys | Walk, also up walls and across ceilings |
| Shift | Run |
| Mouse / wheel | Look around / zoom |
| F | Free camera on and off (Q and E move down and up) |
| Tab | Back to the viewpoint |
| H | Hide the on-screen text |

### Touch

| Touch | Action |
| --- | --- |
| Drag on the lower left | Walk, or fly in the free camera. A small push is slower |
| Drag anywhere else | Look around |
| Pinch | Zoom |
| Run / Fast | Speed up, on and off |
| Up and down arrows | Rise and sink in the free camera |
| Swipe sideways while viewing a place | Next or previous place |

Both landscape and portrait work. **Settings** has a full-screen button.

### Start in a certain place

Add `?at=queen` to the address to start in a certain place: `grove`, `pond`, `arch`, `rocks`, `door`, `hall`, `queen`, `nursery` or `store`.

## The video

The [original-quality 30-second video](https://t9t9.github.io/Ants/media/ants_tour_30s.mp4) is 1920 × 1080 at 60 fps, with music and sound (50 MB). Every frame was rendered by the game itself. The music and sounds are only in the video. The game is silent.

| Time | Scene |
| --- | --- |
| 0:00 | Title |
| 0:02 | Mushroom Grove, walking over pebbles and soil |
| 0:06 | Birch Bridge across the pond |
| 0:10 | Root Arch |
| 0:12 | Rocky Clearing |
| 0:15 | Nest Entrance, going underground |
| 0:19 | Sunlit Chamber |
| 0:22 | Queen's Chamber |
| 0:24 | Nursery |
| 0:27 | Seed Store |

Music: 'Path Through the Mountains' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au

## Screenshots

All screenshots are 1920 × 1080. The mobile ones show the mobile version in Chrome on a PC set up to act like a phone. The rest are from the full 4K version.

### Walking

![An ant walking along a birch log over a pond](media/screenshots/11-walk.jpg)

You steer one ant with a camera that follows behind it. Each of its six legs steps separately. After about a second in a new direction, the camera turns to match.

### Climbing over obstacles

![An ant climbing over a pebble](media/screenshots/12-obstacle.jpg)

Pebbles, twigs, needles, bark and moss are real obstacles. The ant climbs over them and tilts with their shape.

### Climbing walls

![An ant on the bark of a big tree](media/screenshots/13-climb.jpg)

Walk straight into a wall, a rock or a tree, and the ant keeps going up. Ceilings work too.

### Free camera

![Looking across the mushroom caps with the free camera](media/screenshots/14-fly.jpg)

Press F to leave the ant and fly anywhere. Press Enter to walk from where you are looking.

### Nine places

![The start screen with nine places to choose from](media/screenshots/01-start.jpg)

Press 1 to 9, or click a name, to jump to a place.

**1. Mushroom Grove.** Mushrooms as tall as trees, lit from behind by the morning sun.

![Mushroom Grove](media/screenshots/02-grove.jpg)

**2. Birch Bridge.** A fallen birch crosses the pond, with peeling bark, moss and reflections in the water.

![Birch Bridge](media/screenshots/03-pond.jpg)

**3. Root Arch.** The path runs under a giant root, past an acorn bigger than you are.

![Root Arch](media/screenshots/04-arch.jpg)

**4. Rocky Clearing.** Ferns, mossy rocks and mist between the trunks.

![Rocky Clearing](media/screenshots/05-rocks.jpg)

**5. Nest Entrance.** The way underground, at the foot of a tree.

![Nest Entrance](media/screenshots/06-door.jpg)

**6. Sunlit Chamber.** Light falls through a hole in the roof onto moss and small mushrooms.

![Sunlit Chamber](media/screenshots/07-hall.jpg)

**7. Queen's Chamber.** The queen, many times the size of her workers, surrounded by them.

![Queen's Chamber](media/screenshots/08-queen.jpg)

**8. Nursery.** Eggs, larvae and cocoons lie in heaps on the chamber floor.

![Nursery](media/screenshots/09-nursery.jpg)

**9. Seed Store.** The colony's supplies, where a few seeds have started to sprout.

![Seed Store](media/screenshots/10-store.jpg)

### English and Korean, with settings

![The Korean interface with the settings panel open](media/screenshots/15-korean.jpg)

The game starts in English. The KOR and ENG buttons switch the language, and the choice is remembered. Settings has the resolution and the depth of field.

### Touch controls on phones and tablets

![An ant on a birch log over a pond, with a movement stick on the left and a Run button on the right](media/screenshots/16-mobile-walk.jpg)

Put your thumb down on the lower left and a stick appears there. Push it to walk, and drag on the rest of the screen to look around.

### Running with a second finger

![The Run button lit while the ant runs along the log](media/screenshots/17-mobile-run.jpg)

Tap Run without letting go of the stick. Tap it again to walk.

### Free camera on a phone

![Mushroom caps from above, with up, down and Fast buttons](media/screenshots/18-mobile-fly.jpg)

The stick flies, and the arrows move you up and down. Walk here puts the ant down where you are looking.

### Choosing a place by touch

![The Root Arch with a row of place names along the bottom](media/screenshots/19-mobile-places.jpg)

Tap a name, or swipe sideways to go to the next place.

### Portrait

![Three portrait screens: choosing a place, running and the free camera](media/screenshots/20-mobile-portrait.jpg)

Hold the phone upright and the buttons move to fit. From left to right: choosing a place, running, and the free camera.

## Credits

See [CREDITS.md](CREDITS.md) for the models, textures, font and sounds. Licence texts for the bundled libraries and the font are in [LICENSES.txt](LICENSES.txt).

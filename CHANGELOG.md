# Changelog

What changed in each version of OffCut. Versions before 1.0 are betas.

## 0.14.3 beta, 2026-12-31

- **MKV files open much faster** when macOS can play the video inside: it is copied as it is, with no loss of quality. That takes seconds, or about a minute for each hour of film if the sound has to be converted. A fast preview is then made in the background for smooth scrubbing. Other files are converted as before.
- Fast previews of long films take much less space, and files that the open project uses are never cleaned up.
- If a converted copy was deleted, it is made again instead of showing the file as missing.

## 0.14.2 beta, 2026-12-31

- **Converting files** such as MKV and WebM now shows the percentage and the time left, whichever panel is open, with a button to stop it. Several files are converted one after the other.

## 0.14.1 beta, 2026-12-30

- **New colour picker**, smaller and in one style everywhere: a colour field, a hue bar, Hex, RGB or HSL, and saved colours that every project shares. Right-click a saved colour to remove it.

## 0.14.0 beta, 2026-12-30

- **Record screen or camera** (Option+R): a whole screen or one window, a camera, your voice and what the Mac plays, all at once. OffCut itself stays out of the picture. Everything lands at the playhead, starting at the same moment, with the camera small in the corner above the screen.
- **Text to read from** while you record, in a small window above all others, with its own speed and letter size.
- **Retouch faces**: smooth skin, brighten, slimmer, chin, eyes and nose, for the two largest faces in a video or photo. Every slider can have keyframes.
- **Erase something** from a video: drag a box around it. What was behind it is taken from moments when it could be seen.
- **Join cameras**: select videos of the same moment and their sound lines them up into one clip. Then press 1, 2, 3… or click a camera to cut to it at the playhead.
- **Lottie** files (.json and .lottie) work like GIFs. Text inside them is not drawn.
- **Paste settings** (Option+V): give other clips the look, effects or animation of the clip you copied, all of it or some parts.
- **Markers** (Shift+M) on the timeline. Clips snap to them.
- **Outline** around cut-out people and things.
- More **blend modes**, and **curved text**.
- **Sounds cross over** at transitions, and music can give way while someone speaks.
- Projects saved with this version do not open in older ones.

## 0.13.0 beta, 2026-12-30

- **Borders** for pictures and videos: thickness, colour and opacity, inside, on or outside the edge. With a mask, the border follows the mask. Find it under Position and size.
- **Round corners** for pictures and videos, all together or each by itself.
- Shapes: the border can run inside, on or outside the edge, and rectangles can have four different corners.
- Border thickness, colour, opacity and corners can have keyframes.
- **Memes**: a new section with freely licensed meme pictures from Wikimedia Commons. Many famous memes are not free and are missing there; import those yourself. Each picture shows its licence, and Copy credits collects the ones that must be named.
- **Drag onto the picture**: memes, Pixabay photos and videos, and your own media can be dropped where you want them. Memes and Pixabay results can also be dropped on the timeline.
- Projects saved with this version do not open in older ones.

## 0.12.0 beta, 2026-12-24

- **Motion blur** for everything that moves by keyframes, animations, groups or the 3D camera. Set it for one clip under Position and size, for a camera, or for all clips in the project settings. 100% looks like film.
- **Lights** (L) for clips in 3D: a lamp, a spotlight or the sun, with colour, strength, reach and soft shadows. Drag a lamp in the picture or in the 3D view, or let a light point at the clip you click. The first light also spreads flat clips in depth, so that shadows have something to fall on. Each clip can ignore lights or throw no shadow.
- **More keyframes**: effect amounts, colour wheels, curves, single colours, filter strength, green screen, round masks, text size, tracking, line height and outline, and the colours of texts and shapes.
- Changed: the effect that was called Motion blur is now **Speed streaks**.
- Projects saved with this version do not open in older ones.

## 0.11.0 beta, 2026-12-24

- **Groups** (Cmd+G): join clips to move, turn, resize, fade and animate them as one, in 2D and 3D. A group has its own bar on the timeline with its own keyframes and ready-made moves. Moving, trimming, splitting, copying or deleting the bar does the same to everything inside. Double-click a clip in the picture to change it alone. Groups can hold groups.
- **Ungroup** (Shift+Cmd+G) leaves every clip where it is at that moment.
- Camera: **Follow…** keeps it turned to the clip or group you click, however that and the camera move. Right and Up then set how far off the middle it stays.
- Focus on… goes on with the next part when the clip it is on gets split.
- Changed: **Combine** is now Option+G and **Take apart** Option+Shift+G, because Cmd+G is for groups.
- Projects saved with this version do not open in older ones.

## 0.10.2 beta, 2026-12-24

- Fixed: text broke into more lines as it came closer in 3D or was made larger. Its lines now stay as they are at 100% size. Captions still wrap to fit the picture.
- Fixed: very large text was drawn smaller than its size said.
- **Keep its size at any depth** now belongs to each clip and also holds between keyframes and in the 3D view.
- **Ready-made 3D moves** for clips: Fly to me, Fly away, Fly in, Tumble in, Flip in, Spin and Swing.
- Two buttons beneath a 3D clip in the picture: drag them to change its depth, or to tilt and turn it.
- Camera: **Go to…** puts it in front of the clip you click, and **Look at…** turns it to that clip.
- **Focus on…** now stays on the clip you click, wherever it and the camera go.

## 0.10.1 beta, 2026-12-23

- **3D view** (M): the camera, what it sees, its path and the clips in 3D, from above or from the side, with the picture in a corner. Drag the camera to place it, its arrow to turn it, and clips to move them. Click a keyframe on the path to go there.
- Fixed: the scroll bar of the settings could cover the keyframe buttons, so clicks missed them.

## 0.10.0 beta, 2026-12-23

- **3D camera** (C): a camera on the timeline that moves past your clips. Drag the picture to move it, Shift-drag to orbit, scroll to go closer. Its place, orbit, turn, zoom, focus and shake can all have keyframes.
- **3D clips**: Place in 3D gives videos, photos, text and shapes a depth and a tilt. Nearer clips cover farther ones. Adding the first camera turns this on for everything beneath it except captions.
- **11 ready-made moves**, such as push in, orbit, swoop and dolly zoom, each subtle, normal or strong.
- **Focus blur**: what is nearer or farther than the focus goes soft. Focus on… sharpens the clip you click.
- **Spread in depth** places tracks one behind the other without changing the picture, and **Fill the view** enlarges the background until its edges stay out of sight.
- A transition between two cameras is one smooth flight.
- The assistant can add camera moves too.

## 0.9.0 beta, 2026-12-23

- **Shapes**: a new shelf with rectangles, circles, polygons, stars, hearts, speech bubbles, frames, lines and arrows. Drag on the picture to draw one, or click to place it. Shortcuts: U for a rectangle, O for a circle.
- **Pen** (D): click for corners, press and drag for curves. Click the first point to close the path, or press Return to leave it open.
- **Change points**: double-click a path to move, add, bend or remove its points. Any shape can be turned into a path.
- **Animation**: size, roundness, line thickness and the drawn part of a line can all have keyframes. So can the path itself, which then changes from one form to the next.
- **Draw itself**: a line appears as if someone were drawing it, arrowhead first.
- Fills can fade between two colours, and lines can be dashed or dotted.
- Fixed: macOS could ask for the keychain on every Pixabay search. A key is now read once each time OffCut is opened.

## 0.8.3 beta, 2026-12-23

- Fixed: searches with a Jamendo key found almost nothing. OffCut asked only for songs confirmed to be outside YouTube's Content ID, and very few have that mark. Now every song with a suitable licence is shown, the confirmed ones first and marked No Content ID.
- When Jamendo has nothing for a search, OffCut tries Openverse by itself.

## 0.8.2 beta, 2026-12-23

- Fixed: text from other apps could not be pasted into OffCut, such as keys in Settings. The key fields also have a Paste button now.
- Fixed: Copy credits said it had copied, but nothing reached the clipboard.
- Fixed: Cmd+V did not paste clips on the timeline.
- Settings: labels are on a line of their own, above what they are for.

## 0.8.1 beta, 2026-12-23

- The start screen is made of Liquid Glass: the window, buttons, project cards and the bar at the bottom. The editor stays solid, so colours look right.

## 0.8.0 beta, 2026-12-23

- **Music**: search free songs, listen first, and add them with one click. Works without an account for about 10 new searches a day; a free Jamendo key removes that limit and leaves out songs that YouTube claims.
- **Licences and credits**: every download keeps a record of its licence, and Copy credits gives you the text for your video's description.
- **Claimed songs**: mark a song YouTube has claimed, and OffCut warns you before you use it again. Swap a song for another in the same place, with the same volume and fades.
- **Stock**: free photos and videos from Pixabay, with a free key of your own.
- **Settings** (Cmd+,): Claude sign-in and model, keys for the free libraries, microphone, previews and updates. Keys are kept in the macOS keychain.
- The start screen lets the desktop shine through a little.

## 0.7.1 beta, 2026-12-23

- Fixed: the Dock showed another icon while OffCut was open.

## 0.7.0 beta, 2026-12-23

The first version called OffCut, with an icon and an installer.

- **Start screen** with a New project button and your recent projects, each with a picture, its length and its age.
- **Rename projects or move them to the Trash** from the start screen. Your videos and photos are left alone.
- **Updates**: OffCut looks for new versions and installs them when you agree. You choose whether to get betas.
- **House button** in the top bar, which goes back to the start screen (Shift+Cmd+H).

## 0.6.0, 2026-12-23

- **Split vocals and music**: remove the singing, keep only the vocals, or set the level of vocals, drums, bass and other instruments.

## 0.5.0, 2026-12-23

- **Several fonts in one text**: select words to give them their own font, size, colour, bold or italic.
- 34 text styles and 36 caption styles, with glow, colour fades and a box behind the spoken word.
- Tracking, line height, alignment and capitals, for titles and captions.
- A font list you can search, which shows every font in its own letters.
- The left bar scrolls in short windows.
- Fixed: voice-overs were silent when the Mac's default input was a virtual cable.

## 0.4 and earlier

- The editor itself: timeline, keyframes, transitions, effects, filters, colour, masks, green screen and speed curves.
- AI tools that run on the Mac: captions, editing by text, removing pauses and mistakes, background removal, reframing, beat sync, voice cleaning, and an assistant that uses Claude.
- Hardware export to H.264 and HEVC.

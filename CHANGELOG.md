# Changelog

## [0.11.0] - 2026-12-07

Paint behind the night light pods.

### New
- **View → Night light pods**: the extra lights mounted for night stages, in front of the bumper or bonnet, are
  hidden at start so you can paint the panels behind them; turn them on from the menu to see them. The choice is
  remembered, the headlights always stay, and the exported livery icon shows the pods anyway.

## [0.10.2] - 2026-11-27

Projects with many graphics: far less video memory, much faster, and nothing lost any more.

### New
- **File → Exit** (Alt+F4): closes the app, asking first to save unsaved changes.

### Changed
- Images, texts and shapes take far less video memory: a project with 67 layers went from about 4.2 GB to under 1 GB,
  and the editor got about ten times faster with it. Projects with a few layers work as before.
- **File → Open…** with a project made for another car switches to that car by itself and opens it (before, it
  stayed on the car in use and only a line in the status bar said why nothing had opened).

### Fixed
- With many layers, graphics cards with less memory could not keep them all: some layers stayed empty without a
  word, and saving then wrote them empty. Now this hardly happens, and if the video memory runs out anyway the app
  says so, and **Save** asks for a new file instead of overwriting the open one.

## [0.10.1] - 2026-11-27

Projects open whole again.

### Fixed
- **File → Open…**: when one layer of a project could not be read (for example an SVG image with a long header),
  opening stopped there and every layer after it was missing, so saving again lost them. Now every other layer
  opens; a layer that cannot be read stays in the list, empty, keeps its image in the project, and the status bar
  names it.
- SVG images in a project are recognised even with long comments or metadata before the drawing. Projects saved
  with the earlier versions open whole: the graphics were in the file all along.

## [0.10.0] - 2026-11-23

Shapes you draw and can always edit, halftone dots, and a symmetry that really mirrors.

### New
- **Shape** tool (S): draw a figure on the car with corner and curved points; when you close it, it becomes a layer
  of its own. Select it again whenever you like to drag its points and handles or change its **Colour** and
  **Fill**: **Solid**, **Halftone dots** (**Spacing**, **Dots**, **Fade** and **Direction**: the dots get smaller
  across the shape), **Carbon**, **Chalk** or **Spray**. **New shape** (Esc) starts another one; **Shape's view**
  puts back the view you drew it from. Shapes are saved in projects.
- **Halftone dots** brush (**Halftone** tip): paints in dots, smaller towards the brush's soft edge; **Grain** is the
  spacing between the dots. **Fill with the brush colour** fills with dots too.

### Changed
- **On the other side too (symmetry)**: an image is now a true mirror image on the other side (an arrow points
  forward on both sides). Text stays readable; for an image with writing in it, tick **Readable on the other side
  (not mirrored)**. In projects saved before, images with the symmetry now show mirrored on the other side.
- With **Left/right symmetry**, stamps on the other side are mirror images too.
- The **Parts** tool's **Pen** draws smooth edges instead of stepped ones.

## [0.9.1] - 2026-11-20

Images and texts you find by clicking them on the car, and the Xsara's rear window.

### New
- **Move** tool: a click on an image or a text on the car selects its layer, highlighted in the layer list, and a
  drag then moves it from where you took it. Handy when the same sticker is on the car many times.

### Fixed
- **Citroën Xsara WRC**: the brush, the eraser and the images now reach the rear window (**Windows**); before, the
  glass in front stopped them. The Xsara's side windows carry no window banner in the game.

## [0.9.0] - 2026-11-20

The two Lancia Delta S4 of Assetto Corsa Rally 0.7, and two new ways to choose where a layer shows.

### New
- **Lancia Delta S4** (Group B) and **Lancia Delta S4 Evo 2** (Group S), the cars added by the game's 0.7 update,
  with their own livery and the official templates, window banner included. If you have already prepared the cars,
  choose **Prepare the cars again from the game…** in the car list (with the game updated to 0.7) to get them.
- **Parts** tool, **Pen** mode: draw a closed path over the car, with corner and curved points, and the selected
  layer shows (**Show inside**, Enter) or hides (**Hide inside**, Shift+Enter) inside it. **Visible surfaces only**
  takes just what you see; **The other side too** mirrors it.
- **Parts** tool, **Colour** mode: click a colour on the car and the selected layer shows where the layers under it
  have that colour (Shift+click hides it there); **Tolerance** sets how close the colour must be.

## [0.8.0] - 2026-10-19

Carbon fibre, SVG logos, and images you resize and turn right on the car.

### New
- **Carbon fibre** brush (and the **Carbon** tip): paints a woven carbon fibre in the brush's colour (dark grey for
  classic carbon); **Grain** sets the width of a strand. With the Carbon tip, **Fill with the brush colour** fills
  the layer with carbon: with the **Parts** tool, a carbon bonnet takes two clicks.
- **SVG** files for **+ Image**, **+ Texture** and the brush stamps (**Load…**): logos stay sharp at any size, and
  projects keep the SVG itself.
- **Move** tool: **Shift** + drag on the car resizes the selected image or text, **Ctrl** + drag turns it (press
  Shift too for steps of 15°). Each is one step of **Undo**.

## [0.7.1] - 2026-10-19

Painting the bonnet and the doors of the Polo, the Škoda and the 206.

### Changed
- While the cars are being prepared from the game (**Prepare the cars from the game**), a spinning wheel and the
  hourglass pointer show that the work is going on.

### Fixed
- On the **Volkswagen Polo GTI R5**, the **Škoda Fabia RS Rally2** and the **Peugeot 206 WRC** the brush, the
  eraser and the gradient now paint the hood, the doors and the fenders (before, the paint went elsewhere or
  nowhere). The **Parts** tool picks them correctly too. No need to prepare the cars again.

## [0.7.0] - 2026-10-18

Bent text, a brush you can see, and no more lost work.

### New
- Text can be bent as in Illustrator: in a text layer, **Warp** (**Arc**, **Arch**, **Bulge**, **Flag**) and **Bend**,
  from -100% to 100% (negative bends the other way).
- The brush and the eraser show a circle under the pointer, as wide as the **Radius** (two with **Left/right
  symmetry**); over the car it takes the place of the mouse pointer.
- **Unsaved changes**: before closing the window, starting a **New** project, opening another one or changing car,
  the app asks whether to **Save** them.

### Changed
- The hint about the mouse and the views shows with the **View** tool only; the **Shift + click** straight-line hint
  is now under the brush settings.

### Fixed
- Moving a slider (for example **Radius**) no longer makes its value wrap and shift the whole panel.

## [0.6.0] - 2026-10-17

Straight lines and gradients.

### New
- **Gradient** tool (G): drag on the car from where it starts to where it ends, and the selected paint layer fills
  from the **From** colour to the **To** colour, or **To transparent**. **Linear** or **Radial**, with its own
  **Opacity** and **Left/right symmetry**; it shows on the car while you drag. Painting the layer's mask, it makes
  the layer fade out.
- Straight lines: with the brush or the eraser, **Shift + click** draws a straight line from the end of the last
  stroke; hold the button to see the line while you move it.

## [0.5.1] - 2026-10-17

The window banner of the Lancia Delta HF Integrale Evo.

### Fixed
- Lancia Delta HF Integrale Evo: the window banner can be painted. **Windows** showed nothing to paint on; now
  brush, text and images go on the windscreen and the banner is exported with the livery.

## [0.5.0] - 2026-10-17

Ready-made brushes, pen pressure, a tool to paint part by part, and your liveries managed from the app.

### New
- *File → Manage the liveries in the game…*: each car's liveries with their icon, date and size, and how many
  of the 25 are in use. Open a livery's folder, turn it off and on (the game skips it while it is off), or
  move it to the Recycle Bin.
- **Parts** tool (P): click a part of the car (hood, a door, a bumper…) to show the selected layer only
  there, Shift+click to hide it. *Whole part* takes all of it, *The other side too* the mirrored part as well.
- Ten ready-made brushes in the *Brush* menu, with a preview of each: hard round, soft round, spray, chalk, bristles,
  marker, calligraphy nib, spatter, stipple and stars. The colour, radius and opacity you set stay.
- With a drawing tablet, *Radius follows pen pressure*, down to a *Minimum radius* you choose.
- A *View* menu: *UV view* (U), and front, side and top views. The keys 1, 3, 7 (Ctrl for the opposite
  side) and Alt + drag turn the car to them.

### Changed
- Painting is much faster on laptops with two graphics cards: the app now uses the dedicated one.
- *Body* / *Windows* and *Export to the game…* are in the top bar; the tools are icons, named when you hover
  them.
- After an export, *Export* stays off until you change the name or the stickers box, so a livery is not
  written twice by mistake.
- A new app icon.

## [0.4.0] - 2026-10-16

A new look, the game's folder can be chosen by hand, and the window opens where you left it.

### New
- *Preparing the cars* shows the game folder it reads from, and *Choose the game folder…* picks another one,
  for example when the game is not found in your Steam libraries. The app remembers your choice.
- The window opens where you left it, with the same size, and maximized if it was.

### Changed
- A new orange colour for the active buttons and the sliders.
- The layer buttons are icons: + Paint, + Text, + Image, + Texture, Duplicate and Delete. Their names show
  when you hover them.

## [0.3.0] - 2026-10-15

The export button moves to the sidebar, and the app shows where to race your livery.

### New
- *App → ACRK Challenge: races and standings…* opens ACRK Challenge's invitation in your browser, in the
  app's language: weekly challenges and standings for Assetto Corsa Rally drivers.
- After an export, the export window suggests taking the livery to a race there.

### Changed
- *Export to the game…* is now the last button of the sidebar, below the base coat, instead of a
  button in the top bar. *File → Export to the game…* and Ctrl+E work as before.

## [0.2.0] - 2026-10-15

The first public version: a 3D livery editor for every car of Assetto Corsa Rally.

### New
- All 18 cars of the game, prepared from your own installation on first start, each with its own livery
  as a starting point and the official UV template as a guide.
- Layers with masks, blend modes and their own roughness, metallic and clear coat.
- Brushes that paint in 3D, across panels without seams: round, spray and stamps, with left/right symmetry.
- Images and text placed on the car, also mirrored to the other side.
- Undo and redo; project files (`.acrlivery`).
- *Export* writes the livery into the game's liveries folder; the base coat colour is written as the game
  reads it.
- Menus in a top bar (File, Edit, App); the interface in English, Italian, French, German and Spanish (the
  system's language, else English; it can be changed from the App menu).
- Updates from this repository, checked at start and daily, installed with one click; the app installs only
  a setup whose signature it can verify.

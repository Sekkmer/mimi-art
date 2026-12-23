# Mimi Art

[Open Mimi Art](https://sekkmer.github.io/mimi-art/) to draw animated lights for the Arkansek Mimi Pixel and Aero visors in Second Life. Press **Play** to try the twinkle, or choose **New drawing** to start with a blank visor.

## Make your own expression

1. Pick a colour and draw on the dots. Turn off **Mirror** to give each eye a different expression.
2. Use **Copy to next** to carry the drawing forward. Change a few lights and play it back. Set **Frames** to the number you drew. Use one frame for a still.
3. Choose **Arcade** to add a loop, or pick an expression to replace. Choose **Use artwork** to keep your colours or **Use visor tint** to follow the visor’s colours.
4. Choose **Save texture PNG**. The editor packs every frame into a single 2048 × 2048 transparent image.

**Save project** downloads an editable `.mimi-art.json` file. Keep it if you want to make changes later. Use **Open** to pick up where you left off.

## Put it on the visor

You need a full visor with a **Mimi Art** notecard to use your drawing in Second Life.

Upload the PNG as a texture in Second Life. Copy its UUID into the editor. On your full visor, open **Edit → Contents**. The editor makes a separate line for each notecard.

1. Choose **Copy art line** and paste it into **Mimi Art**. Save the card. For the sample, look for Nova in Arcade or type `/77 pack nova`. Replacing a face keeps its existing shortcuts.
2. **Optional** · To play it from chat, choose a shortcut such as `!nova`. Choose **Copy chat line** and paste the result, `pack:nova !nova`, into **Mimi Emotes**. Save and try `!nova` in **Test chat**.

Keep one active art line per name. If a shortcut already appears on another line, remove it there first. To undo a change, put `#` at the start of the line you added and save that card.

## Use it offline

Choose **Download offline editor** at the bottom of the page, then open the downloaded HTML file in a browser. The editor runs entirely in that file. No build, account or installation is required.

The editor processes drawings and texture UUIDs in your browser. The project file includes the drawing and its settings. The texture UUID stays out of that file. The notecard line contains the UUID, so share it only if you intend to share that identifier.

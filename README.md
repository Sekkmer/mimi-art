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

1. Upload the PNG as a texture in Second Life. Copy the texture’s asset UUID.
2. Paste the UUID into Mimi Art in the browser and choose **Copy line**.
3. On the visor, open **Edit → Contents → Mimi Art**. Add the line and save the notecard. Use only one active line per name. Put `#` at the start of the line to restore the original.
4. For the sample, select **Nova** in Arcade or type `/77 pack nova` in Nearby Chat. To trigger it with `!nova`, add `pack:nova !nova` to **Mimi Emotes**.

## Use it offline

Choose **Download offline editor** at the bottom of the page, then open the downloaded HTML file in a browser. The editor runs entirely in that file. No build, account or installation is required.

The editor processes drawings and texture UUIDs in your browser. The project file includes the drawing and its settings. The texture UUID stays out of that file. The notecard line contains the UUID, so share it only if you intend to share that identifier.

# DonClips Resolve Tools

Free color DCTLs and an Instagram Reels safe zone overlay for DaVinci Resolve. Grade a shot in a single node, add anamorphic flares and lens character, and keep your titles clear of the Instagram interface.

![Before and after, Kodak 2383 style](docs/before-after.jpg)

## What's inside

| Tool | What it does | Input |
| --- | --- | --- |
| **Claude_OneNode** | Full grade in one node: light, balance, color, skin, teal and orange, 20 film looks, halation, bloom, vignette, grain | DaVinci Intermediate or Rec.709 2.4 |
| **Claude_Cinematic** | Exposure and balance, hue shift by brightness, print emulation, split tone | DaVinci Intermediate or Rec.709 2.4 |
| **Claude_FilmLook** | Seven-band hue / saturation / luminance control with a film curve, density and split tone | DaVinci Intermediate or Rec.709 2.4 |
| **Anamorphic_Flare** | 14 flare presets, placed by hand or locked to the brightest one or two lights | Display image (Rec.709) |
| **Anamorphic_Lens** | Oval bokeh, edge softness, distortion, color fringing, letterbox | Display image (Rec.709) |
| **DG_Halation_DWG** | Red-orange glow around highlights | DaVinci Wide Gamut / Intermediate |
| **DG_Bloom_DWG** | Soft, wide highlight glow | DaVinci Wide Gamut / Intermediate |
| **DG_Vignette_DWG** | Natural vignette, about 0.6 stop in the corners | DaVinci Wide Gamut / Intermediate |
| **DG_Bleach_Bypass_20** | Bleach bypass at 20% | DaVinci Intermediate |
| **DG_HSV_Sat** | Richer saturation without raising brightness | DaVinci Intermediate |
| **Instagram Safe Zone** | Three 1080x1920 guide overlays for Reels | Edit page title |

The `DG_` tools have no sliders. Set their strength with the node's Key Output Gain.

## Install

**Requirements:** made on DaVinci Resolve Studio 21.2.1 for macOS. The free edition, Windows and Linux have not been tested.

Download the repository with **Code > Download ZIP** and unzip it.

### DCTLs

1. In Resolve, open **Project Settings > Color Management** and click **Open LUT Folder**.
2. Copy the `DCTL` folder from this repository into it. You can rename it, for example to `DonClips`.
3. Restart Resolve.
4. On the Color page, drag the **DCTL** effect from the Effects library onto a node, then pick a file from its **DCTL List**.

Use the DCTL effect, not a LUT slot, so that the sliders appear.

### Instagram Safe Zone

1. Copy the `Instagram Safe Zone` folder from `Fusion` into Resolve's `Fusion/Templates/Edit/Titles` folder. Create any folder that is missing.
   - macOS: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Templates/Edit/Titles`
   - Windows: `%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Templates\Edit\Titles`
2. Restart Resolve. The templates appear on the Edit page under **Effects > Titles**.

An Uzbek version is in `Instagram Safe Zone (UZ)`.

## Claude_OneNode

1. Put it on one node and set **Input Color Space** to match that node: DaVinci Intermediate in a DaVinci Wide Gamut project, or Rec709 Gamma 2.4.
2. Set exposure and balance first.
3. Choose a **Film Stock** and adjust **Film Strength**.
4. If skin shifts too far, turn on **Show Skin Mask**, tune the skin key, then raise **Skin Protect**.

![All film looks in Claude_OneNode](docs/onenode-looks.jpg)

## Anamorphic tools

Use both after your conversion to Rec.709. For a flare that follows a light, set **Track** to *Lock to light* and place **Position** near it. **Show Search** displays the search area.

![Anamorphic flare presets](docs/anamorphic-flare.jpg)

Anamorphic_Lens adds a 2.39 letterbox by default. Set **Letterbox** to *Off* to remove it.

![Anamorphic lens presets](docs/anamorphic-lens.jpg)

## Instagram Safe Zone

Put a template on the top track of a 1080x1920 timeline and keep text and faces inside the outlined area. **Turn the track off before you export.**

![Three safe zone templates](docs/safe-zone.jpg)

| Area | Kept clear |
| --- | --- |
| Top | 250 px |
| Bottom | 250 px, plus 200 px above it for the caption |
| Left and right | 70 px |
| Lower right, beside the buttons | 170 px |

These margins are a practical guide, not an official Instagram specification. The interface changes and differs between phones, and ads may need more space, so check important work in the app.

## Testing

- The images above use a computer-generated scene. The DCTL previews come from running the same DCTL code on a CPU outside Resolve, so expect small differences in Resolve. The safe zone preview is drawn from the coordinates in the template files.
- In those CPU runs, every look and preset shown above gave valid output.
- The 17 looks added in Claude_OneNode v1.3 and the English safe zone labels have not yet been checked inside Resolve.

Found a problem? Open an issue with your Resolve version, operating system, GPU and node color space.

## Credits and trademarks

Created by [DonClips](https://github.com/donclips) with Claude, Anthropic's AI assistant.

The film looks are inspired by well-known film stocks and matched by eye. They are not measured emulations. Kodak, Fujifilm, CineStill, Instagram, DaVinci Resolve, Claude and other names belong to their owners. This project is not affiliated with or endorsed by any of them.

## License

[MIT](LICENSE). Free for personal and commercial work.

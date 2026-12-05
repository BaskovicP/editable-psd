# Editable PSD workflows

## Start with one file

Share `editable-psd.zip`. It includes the instructions, renderer, and demo artwork. Attach it to a ChatGPT conversation that can open ZIP archives in Data Analysis, add the source design if you have one, and send:

> Use the attached editable-psd.zip. Open it in Data Analysis and run the Python script bundled in the skill. Turn my design into an editable Photoshop PSD with live text and separate artwork layers. Give me the PSD, preview, and source ZIP.

Use the plugin uploader for repeat use. In ChatGPT on the web, eligible workspace owners or admins with upload access can open **Admin console → Plugins → Add → Upload plugin** and select `editable-psd.zip`. [Upload a plugin ZIP](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt#upload-or-update-a-plugin-zip-file)

The attachment runs in a chat's Python execution environment and uses Pillow. Direct PDF and SVG import also needs PyMuPDF. Use `--doctor` to check the current environment. [ChatGPT file uploads](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt)

### ZIP bootstrap for the execution agent

For an ordinary chat, locate the attached ZIP in the execution workspace. Use Python to read its bundled instructions and copy the known script member to a temporary directory. This example runs the demo using the archive alone. Substitute the actual uploaded path and the requested render arguments.

```python
from pathlib import Path
from runpy import run_path
from tempfile import TemporaryDirectory
from zipfile import ZipFile

package = Path("/mnt/data/editable-psd.zip")
with ZipFile(package) as archive, TemporaryDirectory() as working:
    instructions = archive.read("skills/editable-psd/SKILL.md").decode("utf-8")
    script = Path(working) / "editable_psd.py"
    script.write_bytes(archive.read("skills/editable-psd/scripts/editable_psd.py"))
    run_path(str(script))["main"](["--demo", "--out", "/mnt/data/psd-output"])
```

## Choose the easiest command

```sh
python editable_psd.py --demo --out output
python editable_psd.py --convert reference.png --out output
python editable_psd.py --convert brochure.pdf --page 2 --ppi 144 --out output
python editable_psd.py --convert clip.mp4 --timestamp 8.5 --out output
python editable_psd.py --stack background.png portrait.png logo.png --out output
python editable_psd.py design.json --out output
python editable_psd.py design.json --canva --out output
python editable_psd.py design-source.zip --set "Headline=New title" --out output
python editable_psd.py --inspect output/design/design.psd
```

`--convert` imports a supported image or selected frame, PDF page, or SVG. Use one-based `--page` and check the returned page information. PDF and SVG use 144 PPI by default. Image inputs keep their original pixel dimensions. Many document types can first be exported as a PDF by their native applications.

For MP4, MOV, M4V, MKV, and WebM, `--timestamp` selects a still in seconds, starting at zero. FFmpeg must be available. The PSD and source ZIP carry the selected still. For video editing, retain the original clip and use a video editor for its timeline and audio. If FFmpeg is unavailable, export a still elsewhere and import it as a PNG.

An image imported directly becomes one movable pixel layer at its preserved dimensions. To edit words printed into the image, use the reconstruction route below. Direct document import recovers supported visible text where possible and keeps complex or already merged content as artwork. Consult the report for the actual result.

`--stack` accepts prepared images from back to front and uses each filename to name its layer. It preserves dimensions and centers smaller images. Give transparent assets a full canvas for fixed placement, or use the layer spec for exact coordinates.

## Open the design in your editor

- **Photoshop or PhotoCraft.** Open the `.psd` as a document. Choose a type layer to edit the text or an artwork layer to reposition it. A missing font can change text appearance. [PhotoCraft](https://getartcraft.com/apps/photocraft)
- **Affinity.** Enable **Settings → General → Import PSD text as text rather than bitmap**, then use **File → Open** on the `.psd`. Save a working copy in Affinity if you plan to continue there. [Affinity PSD import guide](https://www.affinity.studio/blog/how-to-open-a-psd-file)
- **Canva.** Drag the `.psd` onto the Canva homepage in a desktop browser and open the imported design. Canva's beta PSD importer can rasterize some content or substitute fonts. If editability is lost, import the optional `-canva.pptx` the same way. It uses a single page with editable text boxes and separate images, with visible layers included. Expect font or layout differences after Canva import. [Canva PSD guide](https://www.canva.com/help/ai-import/) · [Canva PPTX guide](https://www.canva.com/help/powerpoint-import/)

Request `--canva` on a new render or a replay of a LayerRecast source ZIP. It uses python-pptx. Check availability with `--doctor`. If needed in a local Python environment, install it with `python -m pip install python-pptx`. The regular PSD export uses the usual dependencies. Use the PSD and PNG to verify appearance and the PPTX for Canva import.

## Poster packs, print, and event templates

```sh
python editable_psd.py --demo --formats a3 a4 instagram story --print --qr https://example.com/prijava --out output
python editable_psd.py poster.json --print --bleed-mm 3 --crop-marks --out output
python editable_psd.py poster.json --preflight --out output
python editable_psd.py design-source.zip --csv events.csv --formats a4 instagram --print --out output
```

- **Format pack.** One brief produces one independent PSD, PNG, source ZIP, phone preview, and report per format. A pack ZIP contains all results and a `manifest.json` with their relative paths. `a3` and `a4` are 300 PPI print presets, `instagram` is 1080 × 1350, and `story` is 1080 × 1920. `portrait` and `square` are also available. A compact brief is laid out afresh with the same copy. For an exact layer spec, coordinates and frames adapt to the selected canvas and type and artwork keep their proportions. Review that layout after large aspect-ratio changes.
- **Print.** `--print` adds an RGB print PDF using the full-resolution composite. The companion PSD retains live type and movable artwork. The print PDF has separate trim and bleed boxes. `--bleed-mm` defaults to 3 on each edge. `--crop-marks` adds marks outside the bleed only when requested. In a format pack the tool adds PDFs for A3 and A4. Use the bleed and color requirements from the printer. For custom exact layouts, the PDF takes its physical size from the canvas and PPI. Set `trim_mm: [width, height]` to use an exact physical size that matches the raster's proportions. PDF printing needs PyMuPDF.
- **Preflight.** `--preflight`, a format pack, and print exports include a whole-page phone PNG and a JSON report. It checks fitted and small text, sampled contrast against the rendered artwork, and, for print, effective source-image PPI and the distance of text and QR from the trim. Set a print safety margin with `--safe-mm` and a source resolution threshold with `--min-image-ppi`. Review flags in the PNG. The checks are layout cues and the printer's specifications determine delivery settings.
- **QR.** `--qr` places the supplied HTTP or HTTPS link on an independent layer. A compact brief can also use `"qr": "https://example.com/prijava"`. An exact layout can use `{"kind":"qr","name":"Registration","value":"https://example.com/prijava","x":850,"y":520,"width":170,"height":170}` within its canvas. The report compares decoded content with the supplied URL in the exported PSD composite, full PNG, print PDF, and phone preview when present. For Canva PPTX the check reads the embedded picture. If a smaller format fails, shorten the URL or enlarge the QR and check again. QR generation and validation need OpenCV (`opencv-python-headless`).

For recurring posters, make a UTF-8 CSV with one row per event. Use compact brief fields such as `title`, `date`, `time`, `venue`, `qr`, or the exact layer names from `--inspect` for a LayerRecast source ZIP. An optional `output_name` names the row. Leaving a cell blank keeps the template value. Use the exact name of an artwork layer as a column and the image filename as its value to replace it inside the same frame. Put replacement images next to the CSV or in a subfolder.

```csv
output_name,Title,Date,Time,Venue,Parish church illustration,QR code
parish-june,Župno ljeto,13. lipnja,18:30,Dvorište župne crkve,images/june.png,https://example.com/lipanj
parish-july,Župno ljeto,11. srpnja,19:00,Župna dvorana,,https://example.com/srpanj
```

## Reconstruct a flattened reference

1. **Inventory the elements.** Identify the layout, copy blocks, background, important art, and marks. Match the target dimensions. Use the user's exact wording and verify OCR against the visual reference, including punctuation and diacritics.
2. **Prepare the assets.** Use a text-free background plate and one PNG per independently placed piece of artwork. On a solid background, color-matched rectangles can cover the old words and marks while leaving the surrounding design intact. For textured or photographic backgrounds, restore only the occupied areas and inspect where the old text sat. Use the actual source for logos, signatures, and QR codes. Crop and place codes at their original size whenever possible. A portrait and background scene that are already merged may be best retained as one coherent artwork layer.
3. **Lay out native type.** Create one text layer per independently edited copy block. Where strokes or rendering from the original are unavailable, match the closest font and disclose material substitutions. For tight positioning, set an explicit baseline and `scaleX`; use a text box for copy that should fit automatically.
4. **Compare and test.** Inspect the PSD layer report and the PNG beside the reference. Confirm the type layers are truly editable and the movable artwork is individually named. Check repeated text, clipping, transparent edges, and critical code pixels. When available, use an editor on a separate test copy to select type and move an artwork layer.

## Exact layer spec

The JSON below adapts the layout to any design, rather than a fixed poster template. Dimensions and coordinates are in pixels. Layers run from back to front.

```json
{
  "output_name": "community-workshop",
  "width": 1200,
  "height": 800,
  "ppi": 144,
  "layers": [
    {"kind": "image", "name": "Clean background", "file": "background.png",
     "x": 0, "y": 0, "width": 1200, "height": 800},
    {"kind": "image", "name": "Original logo", "file": "logo.png",
     "x": 75, "y": 60, "width": 160, "height": 160},
    {"kind": "text", "name": "Headline", "text": "An evening together",
     "x": 270, "y": 195, "size": 74, "font": "serif-bold", "color": "#22342D",
     "scaleX": 0.96},
    {"kind": "rect", "name": "Accent rule", "color": "#A96449",
     "x": 270, "y": 218, "width": 780, "height": 3}
  ]
}
```

- **Text.** `x` is the horizontal anchor and `y` is the first baseline. Set `align` to `left`, `center`, or `right`. Use `box: [x, y, width, height]` instead for auto-fitting. Optional `lineHeight` controls multiline spacing. `scaleX` is the horizontal scale, with 1 preserving the original proportions.
- **Precise type appearance.** Optional `previewFile` with integer `previewX` and `previewY` places a transparent, text-only rendering for a native type layer's starting appearance. Keep the matching live text, font, and baseline in the spec. A `--set` revision regenerates the type appearance from those editable settings.
- **Fonts.** Choose `sans`, `sans-bold`, `serif`, `serif-bold`, or `serif-italic`. For a custom font, supply its PostScript name in `font` and an accessible path in `fontFile`. A font used to preview a text layer may also be needed on the editing computer.
- **Artwork.** Supply a local file, top-left position, and fit-box size. `contain` is the default and `cover` fills the box by cropping. `cutout: true` checks alpha and trims transparent margins before placement. Leave it off when exact crop padding or QR quiet margins matter.
- **Rectangles.** A color fills the canvas by default. Give the rectangle its own position and dimensions for smaller shapes, or use `strokeWidth` for an outline.
- **Names and revisions.** Set `output_name` to choose a stable base name and use `--name` for a one-time override. The source ZIP contains the PSD, PNG, expanded layout, and referenced images and fonts. Replaying it creates a new revision. Direct edits already made in Photoshop belong in that edited PSD.

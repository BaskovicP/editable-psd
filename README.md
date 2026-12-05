# Editable PSD

Turn a design brief, screenshot, image, or document page into a layered Photoshop file. Edit the wording with Photoshop’s Type tool and move artwork by selecting its layer.

**[Download editable-psd.zip](https://github.com/BaskovicP/editable-psd/releases/latest/download/editable-psd.zip)**

The ZIP contains the skill instructions, Python renderer, and demo artwork.

![A fictional Croatian parish poster beside a diagram of its editable title, date, time, and independent illustrations](docs/images/layered-psd-demo.png)

## Use it in ChatGPT

1. Download the ZIP and attach it to a ChatGPT conversation that supports ZIP files in Data Analysis.
2. Attach your reference design or describe the design you want.
3. Send this prompt.

> Open the attached editable-psd.zip in Data Analysis and use the bundled renderer to make a layered Photoshop PSD. Keep the wording editable and put important artwork on separate movable layers. Return the PSD, PNG preview, and source ZIP.

For repeat use, eligible ChatGPT workspace owners or admins can upload the same ZIP through **Admin console → Plugins → Add → Upload plugin**. When the plugin is available in your workspace, enable it and ask for an editable PSD. [ChatGPT ZIP uploads](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt) · [Plugin upload guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt#upload-or-update-a-plugin-zip-file)

## What you can edit

| Input | What the skill can do |
| --- | --- |
| A prompt or several assets | Build a new layout with native type and separately named artwork layers. |
| A poster, screenshot, or scan | Rebuild visible words as editable type and separate important graphics where the source allows it. Some artwork may stay grouped. |
| A PDF page or SVG | Recover supported visible text as editable type with PyMuPDF. Complex graphics can stay together in one artwork layer. |
| A single image for direct conversion | Preserve the image on its own pixel layer. Ask for reconstruction to edit the words printed into the image. |

The demo shows a real revision of the same layout. The time moves from **17:00** to **18:30** on its own editable type layer.

![Actual PSD previews before and after the Time layer changed from 17:00 to 18:30](docs/images/editable-type-before-after.png)

## Open the results

- **PSD** — Select a text layer and use the Type tool to edit it. Select an artwork layer and use the Move tool to reposition it.
- **PNG** — View or share the composed design.
- **Source ZIP** — Attach it for a new revision. It includes the layout, assets, and exported files. Keep the PSD that you have edited by hand in Photoshop for subsequent Photoshop edits.

## Run locally

With Python and Pillow installed, extract the ZIP or clone this repository and run the demo from its root.

```sh
python3 skills/editable-psd/scripts/editable_psd.py --demo --out output
```

Use `--doctor` to check the environment and `--help` for direct image conversion, PDF or SVG import, image stacking, and source ZIP revisions. [Detailed workflow](skills/editable-psd/references/workflows.md)

# Editable PSD

**Change the headline, update the date, or move a logo in Photoshop.** Editable PSD turns a reference design or a fresh brief into a Photoshop file with live text and named layers you can select and move.

[**Download the plugin ZIP**](https://github.com/BaskovicP/editable-psd/releases/latest/download/editable-psd.zip) · [Try it in ChatGPT](#try-it-in-chatgpt) · [See the examples](#see-what-gets-edited)

Share one ZIP. It contains the skill instructions, renderer, and demo.

![Fictional parish poster and its 12-layer PSD stack with seven editable text layers](docs/images/layered-psd-demo.png)

## Try it in ChatGPT

1. Attach `editable-psd.zip` to a ChatGPT conversation that supports ZIP files in Data Analysis.
2. Add your screenshot, flyer, or artwork, or describe the design you want.
3. Send this prompt.

> Open the attached editable-psd.zip in Data Analysis. Turn my design into a layered Photoshop PSD. Keep the text editable and put the important graphics on separate layers. Give me the PSD, a PNG preview, and a source ZIP.

Want to see the result first? Send the ZIP by itself and ask ChatGPT to run the built-in demo. [ChatGPT file uploads](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt)

## See what gets edited

### Update a single detail

The parish flyer’s **Time** layer changes from **17:00** to **18:30**. The original PSD has 12 named layers, including seven editable text layers.

![Original and revised poster crops with the time changed from 17:00 to 18:30](docs/images/editable-type-before-after.png)

### Rebuild a flattened design

This workshop card started as a single PNG. In the reconstructed PSD, the headline and schedule became editable text. The example changes “Zimska radionica” to “Proljetna radionica” and moves the round mark to the right on its own layer.

![The original flattened workshop card alongside a revised PSD preview with editable text and a separately movable round mark](docs/images/image-to-editable-psd.png)

## What you can bring

| Starting point | What Editable PSD does |
| --- | --- |
| A sketch, a brief, or separate assets | Builds a layout with editable type and named artwork layers. |
| A flattened flyer, screenshot, or scan | Rebuilds the visible text and isolates graphics that can be separated cleanly. A photo or complex illustration can stay together as one layer. |
| A PDF page or SVG | Recovers supported visible text when PyMuPDF is available. You can also export a slide or document page to PDF first. |

## What you get

- **Layered PSD** — Open it in Photoshop. Use the Type tool to edit copy and the Move tool to position individual artwork layers.
- **PNG preview** — Review the composition or share a quick proof.
- **Source ZIP** — Attach it in ChatGPT to generate another version from the layout and source assets. Continue edits made by hand in Photoshop in that PSD.

## Install for repeat use

In an eligible ChatGPT workspace, a workspace owner or admin with upload access can add the same ZIP through **Admin console → Plugins → Add → Upload plugin**. Enable Editable PSD when it becomes available, then ask for a layered PSD in a chat. [Plugin upload guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt#upload-or-update-a-plugin-zip-file)

<details>
<summary>Run locally with Python</summary>

With Python and Pillow installed, extract the ZIP or clone this repository. From its root, run:

```sh
python3 skills/editable-psd/scripts/editable_psd.py --demo --out output
```

Use `--doctor` to check your environment or `--help` to see the image, PDF, SVG, layer stack, and revision commands. [Detailed workflow](skills/editable-psd/references/workflows.md)

</details>

# LayerRecast

**Turn a flat design into editable layers.** Rebuild a flyer or screenshot, or start with a fresh brief. Change the headline, update the date, or move a logo on its own layer. Open the PSD in Photoshop, PhotoCraft, or Affinity. You can also request a Canva import file.

[**Download the plugin ZIP**](https://github.com/BaskovicP/editable-psd/releases/latest/download/editable-psd.zip) · [**Upute na hrvatskom**](#upute-na-hrvatskom) · [Try it in ChatGPT](#try-it-in-chatgpt) · [See the examples](#see-what-gets-edited)

The ZIP includes the skill instructions, renderer, and demo. In ChatGPT, look for the plugin named **Editable PSD**.

![Fictional parish poster and its 12-layer PSD stack with seven editable text layers](docs/images/layered-psd-demo.png)

## Try it in ChatGPT

1. Attach `editable-psd.zip` to a ChatGPT conversation that supports ZIP files in Data Analysis.
2. Add your screenshot, flyer, or artwork, or describe the design you want.
3. Send this prompt.

> Open the attached editable-psd.zip in Data Analysis. Turn my design into a layered Photoshop PSD. Keep the text editable and put the important graphics on separate layers. Give me the PSD, a PNG preview, and a source ZIP.

Want to see the result first? Send the ZIP by itself and ask ChatGPT to run the built-in demo. [ChatGPT file uploads](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt)

## Upute na hrvatskom

LayerRecast pretvara sliku, plakat ili predložak u Photoshop datoteku s tekstom koji možeš uređivati i grafikama koje možeš pomicati. U ChatGPT-u se plugin zove **Editable PSD**.

**[Preuzmi editable-psd.zip](https://github.com/BaskovicP/editable-psd/releases/latest/download/editable-psd.zip).** Za preuzimanje ti ne treba GitHub račun. Datoteka će obično biti u mapi **Preuzimanja**. U ChatGPT učitaj ZIP u tom obliku.

### Dodaj plugin u ChatGPT

1. Ako u svom ChatGPT radnom prostoru imaš dopuštenje za dodavanje dodataka, otvori [Admin console](https://admin.openai.com/) i odaberi taj radni prostor.
2. Otvori **Plugins → Add → Upload plugin** i odaberi preuzetu datoteku `editable-psd.zip`.
3. Kad **Editable PSD** bude dostupan u tvom radnom prostoru, otvori novi razgovor, upiši `@`, odaberi **Editable PSD** i priloži sliku, plakat, snimku zaslona ili PDF. Možeš i opisati dizajn koji želiš.

> Pomoću dodatka Editable PSD pretvori moj dizajn u Photoshop datoteku. Tekst ostavi kao slojeve koje mogu uređivati, a važne grafike stavi na zasebne slojeve koje mogu pomicati. Daj mi PSD, PNG pregled i ZIP s izvornim datotekama.

### Ako nemaš opciju Upload plugin

Otvori običan [ChatGPT razgovor](https://chatgpt.com/) koji podržava analizu podataka (**Data Analysis**) i rad sa ZIP datotekama. Klikni **+ → Add photos & files**, priloži isti ZIP i svoj dizajn te pošalji gornju poruku. Na početak dodaj rečenicu „Otvori priloženi ZIP i pokreni alat koji je u njemu.” Za prvu probu možeš priložiti samo ZIP i zatražiti ugrađeni demo.

**Što otvaraš u Photoshopu?** Preuzmi `.psd`. Klikni tekstni sloj i koristi alat **Type (T)** za promjenu teksta ili odaberi grafički sloj i pomakni ga alatom **Move (V)**. PNG služi za pregled, a ZIP s izvornim datotekama za novu verziju u ChatGPT-u. [Slikovni primjeri](#see-what-gets-edited)

[Službene upute za dodavanje plugina](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt#upload-or-update-a-plugin-zip-file) · [Prilaganje ZIP datoteka u ChatGPT](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt)

### PhotoCraft, Affinity i Canva

- **PhotoCraft.** Otvori `.psd` u PhotoCraftu. U ugrađenom primjeru provjerili smo promjenu vremena i pomicanje ilustracije na zasebnom sloju te ponovno otvaranje spremljenog PSD-a. [PhotoCraft](https://getartcraft.com/apps/photocraft)
- **Affinity.** U postavkama **Settings → General** uključi **Import PSD text as text rather than bitmap** pa otvori `.psd` kroz **File → Open**. [Službene upute za PSD](https://www.affinity.studio/blog/how-to-open-a-psd-file)
- **Canva.** Na računalu povuci `.psd` na početnu stranicu Canva.com i otvori uvezeni dizajn. Ako Canva promijeni slojeve ili tekst, zatraži i PPTX za Canvu. PPTX sadrži uređive tekstne okvire i zasebne slike. Nakon uvoza provjeri fontove i raspored. [Uvoz PSD-a](https://www.canva.com/help/ai-import/) · [Uvoz PPTX-a](https://www.canva.com/help/powerpoint-import/)

> Napravi uređivi poster i daj mi PSD, PNG pregled i dodatni PPTX za Canvu. U PPTX-u ostavi tekst u zasebnim okvirima, a svaku važnu grafiku kao zasebnu sliku.

**Želiš plakat iz videa?** Priloži video i navedi trenutak, primjerice „Uzmi kadar na 8,5 sekundi kao pozadinu plakata”. Za izdvajanje kadra treba FFmpeg. Ako nije dostupan, priloži taj kadar kao PNG. Vremensku crtu i zvuk nastavljaš uređivati u izvornom videu.

## See what gets edited

### Update a single detail

The parish flyer’s **Time** layer changes from **17:00** to **18:30**. The original PSD has 12 named layers, including seven editable text layers.

![Original and revised poster crops with the time changed from 17:00 to 18:30](docs/images/editable-type-before-after.png)

### Rebuild a flattened design

This workshop card started as a single PNG. In the reconstructed PSD, the headline and schedule became editable text. The example changes “Zimska radionica” to “Proljetna radionica” and moves the round mark to the right on its own layer.

![The original flattened workshop card alongside a revised PSD preview with editable text and a separately movable round mark](docs/images/image-to-editable-psd.png)

## What you can bring

| Starting point | What LayerRecast does |
| --- | --- |
| A sketch, a brief, or separate assets | Builds a layout with editable type and named artwork layers. |
| A flattened flyer, screenshot, or scan | Rebuilds the visible text and isolates graphics that can be separated cleanly. A photo or complex illustration can stay together as one layer. |
| A PDF page or SVG | Recovers supported visible text when PyMuPDF is available. You can also export a slide or document page to PDF first. |
| An MP4, MOV, M4V, MKV, or WebM | Uses FFmpeg to extract a still at a specified time. The frame becomes artwork you can use in a design. |

## What you get

- **Layered PSD** — Open it in Photoshop, PhotoCraft, or Affinity. Use text layers to edit copy and select artwork layers to move them independently.
- **PNG preview** — Review the composition or share a quick proof.
- **Source ZIP** — Attach it in ChatGPT to generate another version from the layout and source assets. Continue edits made by hand in Photoshop in that PSD.
- **Optional Canva PPTX** — Import a one-page design with live text boxes and separate images. The export uses python-pptx. [Editor instructions](skills/editable-psd/references/workflows.md#open-the-design-in-your-editor)

## Install for repeat use

In an eligible ChatGPT workspace, a workspace owner or admin with upload access can add the same ZIP through **Admin console → Plugins → Add → Upload plugin**. Enable Editable PSD when it becomes available, then ask for a layered PSD in a chat. [Plugin upload guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt#upload-or-update-a-plugin-zip-file)

<details>
<summary>Run locally with Python</summary>

With Python and Pillow installed, extract the ZIP or clone this repository. From its root, run:

```sh
python3 skills/editable-psd/scripts/editable_psd.py --demo --out output
```

Use `--doctor` to check your environment or `--help` to see the video frame, Canva, image, PDF, SVG, layer stack, and revision commands. [Detailed workflow](skills/editable-psd/references/workflows.md)

</details>

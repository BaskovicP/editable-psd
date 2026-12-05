# LayerRecast

**Turn a flat design into editable layers.** Rebuild a flyer or screenshot, or start with a fresh brief. Change the headline, update the date, or move a logo on its own layer. Open the PSD in Photoshop, PhotoCraft, or Affinity. You can also request a Canva import file.

[**Download the plugin ZIP**](https://github.com/BaskovicP/editable-psd/releases/latest/download/editable-psd.zip) · [**Upute na hrvatskom**](#upute-na-hrvatskom) · [Poster packs](#poster-packs--paketi-plakata) · [ChatGPT prompts](#english) · [Terminal commands](#terminal-commands--naredbe-za-terminal) · [See the examples](#see-what-gets-edited)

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
- **Canva.** Na računalu povuci `.psd` na početnu stranicu Canva.com i otvori uvezeni dizajn. U ugrađenom primjeru provjerili smo promjenu vremena i zasebno pomicanje ilustracije crkve. Obje izmjene ostale su nakon ponovnog otvaranja. Ako Canva pri uvozu drugog dizajna spoji elemente, zatraži PPTX s tekstnim okvirima i zasebnim slikama. [Uvoz PSD-a](https://www.canva.com/help/ai-import/) · [Uvoz PPTX-a](https://www.canva.com/help/powerpoint-import/)

> Napravi uređivi poster i daj mi PSD, PNG pregled i dodatni PPTX za Canvu. U PPTX-u ostavi tekst u zasebnim okvirima, a svaku važnu grafiku kao zasebnu sliku.

**Želiš plakat iz videa?** Priloži video i navedi trenutak, primjerice „Uzmi kadar na 8,5 sekundi kao pozadinu plakata”. Za izdvajanje kadra treba FFmpeg. Ako nije dostupan, priloži taj kadar kao PNG. Vremensku crtu i zvuk nastavljaš uređivati u izvornom videu.

## ChatGPT prompts / Upiti za ChatGPT

### Hrvatski

Ako si priložio ZIP u običan razgovor, na početak upita dodaj „Otvori priloženi `editable-psd.zip` u analizi podataka i pokreni alat koji je u njemu.” Ako je plugin već dodan, odaberi **Editable PSD** u razgovoru. Zatim kopiraj jedan upit i prilagodi detalje.

| Što želiš | Kopiraj u ChatGPT |
| --- | --- |
| Isprobati demo | Pokreni ugrađeni demo i daj mi PSD, PNG pregled i ZIP s izvornim datotekama. Ispiši koji su slojevi uređivi. |
| Napraviti novi plakat | Napravi A4 plakat za župno druženje. Naslov, datum, vrijeme i mjesto stavi u zasebne uređive tekstne slojeve. Ilustraciju crkve i ukrase stavi na zasebne slojeve. Označi podatke koje još trebam potvrditi. |
| Obnoviti plakat sa slike | Pretvori priloženi plakat u uređivi PSD. Prepiši tekst s dijakritičkim znakovima, obnovi pozadinu ispod starih slova i rekreiraj tekst kao uređive slojeve. Izdvoji logo i važne ilustracije gdje je to moguće. |
| Uvesti stranicu PDF-a | Pretvori drugu stranicu ovog PDF-a u PSD pri 144 PPI. Zadrži uređivi tekst gdje ga možeš prepoznati i reci što je ostalo spojeno u slici. |
| Složiti gotove slike | Složi priložene slike u PSD ovim redom od dna prema vrhu: pozadina, ilustracija, logo. Sačuvaj prozirnost i nazovi svaki sloj. |
| Uzeti kadar iz videa | Izdvoji kadar na 8,5 sekundi i koristi ga kao pozadinu plakata. Dodaj naslov na zaseban uređivi sloj. |
| Dobiti paket za cijeli događaj | Izradi isti plakat u A3 i A4 za tisak, za Instagram objavu i za Story. Prilagodi raspored svakom formatu, zadrži iste podatke i daj mi sve u jednom ZIP-u. Dodaj QR za priloženu poveznicu i provjeri ga u izvozu. |
| Ispraviti tekst | Otvori priloženi LayerRecast `-source.zip`. Promijeni vrijeme u `18:30`, zadrži ostale elemente i izvezi novu verziju. |
| Pripremiti za Canvu | Daj mi PSD i dodatni PPTX za Canvu. U PPTX-u zadrži zasebne uređive tekstne okvire i slike. |
| Provjeriti PSD | Pregledaj ovaj PSD. Ispiši dimenzije i nazive slojeva te reci koji su stvarno uređivi tekst, a koji su slike. |

### English

If you attached the ZIP to an ordinary chat, start with “Open the attached `editable-psd.zip` in Data Analysis and run the tool inside it.” If the plugin is installed, select **Editable PSD** in the chat. Then copy a prompt and fill in your details.

| What you want | Copy into ChatGPT |
| --- | --- |
| Try the demo | Run the built-in demo and give me the PSD, PNG preview, and source ZIP. List the editable layers. |
| Create a new poster | Make an A4 poster for a parish gathering. Put the title, date, time, and venue in separate editable text layers. Put the church illustration and decorations on separate layers. Mark any details I still need to confirm. |
| Rebuild a flat poster | Rebuild this poster as an editable PSD. Transcribe the copy with its accents, clean the artwork where the old lettering appears, and recreate it as live text. Separate the logo and key illustrations where possible. |
| Import a PDF page | Convert page two of this PDF to a PSD at 144 PPI. Preserve supported text as editable type and tell me what remains merged into an image. |
| Stack prepared images | Assemble the attached images into a PSD from back to front: background, illustration, logo. Preserve transparency and name each layer. |
| Use a frame from a video | Extract the frame at 8.5 seconds and use it as the poster background. Add the headline as a separate editable text layer. |
| Get a whole event pack | Make A3 and A4 print posters, an Instagram post, and a Story from this brief. Keep the event details the same, adapt each layout, and give me one ZIP. Add a QR for the supplied link and check it in the exports. |
| Revise the copy | Open the attached LayerRecast `-source.zip`. Change the time to `18:30`, keep the other elements, and export a new version. |
| Prepare a Canva import | Give me a PSD and a Canva-ready PPTX. Keep editable text boxes and images separate in the PPTX. |
| Check a PSD | Inspect this PSD. List its dimensions and layer names, and identify which layers are live text and which are images. |

## Terminal commands / Naredbe za terminal

**HR** Preuzmi i raspakiraj ZIP. Otvori terminal u mapi `skills/editable-psd/scripts`, gdje je `editable_psd.py`. Primjere poput `poster.json` zamijeni nazivom svoje datoteke ili punom putanjom. Ako na Windowsu koristiš Python Launcher, zamijeni `python3` s `py`.

**EN** Download and extract the ZIP. Open a terminal in `skills/editable-psd/scripts`, where `editable_psd.py` is located. Replace example filenames such as `poster.json` with your own filenames or full paths. On Windows with the Python Launcher, use `py` in place of `python3`.

### Setup and demo / Postavljanje i demo

```sh
python3 -m pip install Pillow
python3 -m pip install PyMuPDF python-pptx opencv-python-headless
python3 editable_psd.py --help
python3 editable_psd.py --doctor
python3 editable_psd.py --guide
python3 editable_psd.py --demo --out output
```

**HR** Pillow je potreban za izradu PSD-a. PyMuPDF je opcionalan za uvoz PDF-a i SVG-a te izvoz PDF-a za tisak, python-pptx za PPTX, OpenCV za QR, a FFmpeg za kadar iz videa. `--doctor` provjerava dostupnost tih mogućnosti.

**EN** Pillow is required to create a PSD. Optional features use PyMuPDF for PDF and SVG import and print PDF export, python-pptx for PPTX, OpenCV for QR, and FFmpeg for video frames. Use `--doctor` to check availability.

### Create, import, and stack / Izrada, uvoz i slaganje

```sh
python3 editable_psd.py poster.json --out output
python3 editable_psd.py --convert reference.png --out output
python3 editable_psd.py --convert brochure.pdf --page 2 --ppi 144 --out output
python3 editable_psd.py --convert logo.svg --out output
python3 editable_psd.py --convert animation.gif --page 3 --out output
python3 editable_psd.py --convert clip.mp4 --timestamp 8.5 --out output
python3 editable_psd.py --stack background.png illustration.png logo.png --out output
```

**HR** `--page` broji od 1. `--timestamp` je u sekundama i koristi točku za decimale. `--ppi` određuje razlučivost uvoza. Zadana vrijednost je 144 za PDF i SVG, a 72 za slike i kadrove. `--stack` slaže slike od dna prema vrhu. Izravni uvoz slike ili kadra daje jedan slikovni sloj. Za uređivanje slova utisnutih u sliku koristi upit za obnovu plakata.

**EN** `--page` starts at 1. `--timestamp` is in seconds and uses a decimal point. `--ppi` sets the import resolution and defaults to 144 for PDF and SVG, and 72 for images and video frames. `--stack` places images from back to front. Direct image or video-frame import creates a single pixel layer. Use the poster reconstruction prompt to recover text printed into an image.

### Check, revise, and export / Provjera, izmjene i izvoz

These commands use the demo output from a fresh `output` folder. Ove naredbe koriste demo koji je izrađen u novoj mapi `output`.

```sh
python3 editable_psd.py --inspect output/parish-gathering/parish-gathering.psd
python3 editable_psd.py output/parish-gathering/parish-gathering-source.zip --out output --name parish-copy
python3 editable_psd.py output/parish-gathering/parish-gathering-source.zip --set "Time=18:30" --set "Title=Župno ljeto" --out output --name parish-evening
python3 editable_psd.py output/parish-gathering/parish-gathering-source.zip --canva --out output --name parish-canva
```

**HR** `--inspect` prikazuje stvarne nazive slojeva za `--set`. `--out` određuje mapu rezultata, a `--name` osnovni naziv datoteka. Kod ponovnog izvoza pod istim nazivom alat stvara novu mapu, primjerice `parish-gathering-v2`. `--canva` dodaje PPTX uz PSD. Za revizije čuvaj LayerRecastov `-source.zip` s rasporedom i slikama.

**EN** `--inspect` shows the exact layer names to use with `--set`. `--out` selects the output folder, and `--name` sets the base filename. Reusing the same name creates a new folder such as `parish-gathering-v2`. `--canva` adds a PPTX alongside the PSD. Keep the LayerRecast `-source.zip` with the layout and images for future revisions.

## Poster packs / Paketi plakata

**HR** Iz jednog briefa dobiš zasebne uređive PSD-ove za A3, A4, Instagram objavu 4:5 i Story 9:16. `--print` dodaje RGB PDF za tiskaru s podesivim napustom i opcionalnim oznakama reza. `--preflight` daje pregled za mobitel i prijavljuje presitan tekst, slab kontrast, blizinu reza i nisku stvarnu razlučivost slika za tisak. `--qr` stavlja QR na zaseban sloj i uspoređuje očitanu poveznicu s onom koju si naveo. Uz `--csv` jedan redak predstavlja jedan događaj i može promijeniti tekst, sliku ili QR u istom predlošku.

**EN** Turn one brief into separate editable PSDs for A3, A4, an Instagram post, and a Story. `--print` adds an RGB print PDF with adjustable bleed and optional crop marks. `--preflight` gives you a phone preview and flags small type, low contrast, content near trim, and low effective print resolution. `--qr` places a QR on its own layer and compares the decoded link with your input. Use `--csv` to apply one row of text, images, and QR values per event to a reusable template.

```sh
python3 editable_psd.py --demo --formats a3 a4 instagram story --print --qr https://example.com/prijava --out output
python3 editable_psd.py poster.json --print --bleed-mm 3 --crop-marks --out output
python3 editable_psd.py poster.json --preflight --out output
python3 editable_psd.py design-source.zip --csv events.csv --formats a4 instagram --print --out output
```

[CSV examples, print settings, and QR checks / CSV primjeri, postavke tiska i provjera QR-a](skills/editable-psd/references/workflows.md#poster-packs-print-and-event-templates)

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

[Run from a terminal](#terminal-commands--naredbe-za-terminal) · [Detailed workflow and layer specification](skills/editable-psd/references/workflows.md)

# LayerRecast

**Dobiješ uređivu Photoshop datoteku (.psd) koju možeš sam prilagoditi.** Otvori je u Photoshopu, promijeni naslov ili datum, pomakni ilustraciju i dotjeraj raspored. Tekst ostaje uređiv, a ilustracije, logo i pozadina mogu imati zasebne slojeve.

**Get an editable Photoshop file (.psd) and make the final adjustments yourself.** Change the headline or date as text, move artwork on its own layer, and fine-tune the layout in Photoshop.

[**Preuzmi ZIP / Download ZIP**](https://github.com/BaskovicP/editable-psd/releases/latest/download/editable-psd.zip) · [Kreni u ChatGPT-u](#upute-na-hrvatskom) · [Start in English](#quick-start-in-english) · [Primjeri / Examples](#primjeri) · [Svi upiti / All prompts](#chatgpt-prompts--upiti-za-chatgpt)

![Župni plakat uz PSD slojeve: uređivi tekst te zasebne ilustracije, okvir i pozadina](docs/images/layered-psd-demo.png)

Sedam uređivih tekstnih slojeva i dvije samostalne ilustracije. / Seven editable text layers and two independent illustrations.

## Primjeri

### Promijeni samo vrijeme / Change just the time

![Izvorno i izmijenjeno vrijeme na župnom plakatu](docs/images/editable-type-before-after.png)

Na istom plakatu **17:00** postaje **18:30** uređivanjem jednog sloja. / Change **17:00** to **18:30** by editing one layer.

### Obnovi plakat sa slike / Rebuild a flat design

![Izvorni plakat za radionicu kao jedna slika uz obnovljeni plakat s drugim naslovom i pomaknutim znakom](docs/images/image-to-editable-psd.png)

> Pretvori ovaj plakat u uređivi PSD. Zadrži naslov kao tekst, a znak stavi na zaseban sloj. / Rebuild this poster as an editable PSD. Keep the headline as text and put the mark on its own layer.

### Jedan plakat, četiri formata / One poster, four formats

![Četiri izvoza istog župnog plakata — A3, A4, Instagram 4:5 i Story 9:16](docs/images/format-pack.png)

Isti sadržaj, raspored prilagođen svakom formatu i jedan ZIP za preuzimanje. / Same event details, a layout for each format, and one ZIP to download.

### Ponovi dizajn za idući događaj / Reuse the layout for the next event

![Dva župna plakata iz istog predloška s različitim naslovima, datumima i lokacijama](docs/images/recurring-events.png)

> Izradi po jedan plakat iz svakog retka tablice. Zadrži isti predložak i promijeni naziv, datum, vrijeme i mjesto. / Make one poster per spreadsheet row. Keep the same template and update the title, date, time, and venue.

## Upute na hrvatskom

1. Preuzmi `editable-psd.zip`. Za preuzimanje ti ne treba GitHub račun.
2. Priloži ZIP u novi ChatGPT razgovor s analizom podataka. Dodaj sliku ili opiši plakat koji želiš.
3. Kopiraj upit ispod. Za prvu probu dovoljno je priložiti ZIP i zatražiti ugrađeni demo.

> Otvori priloženi ZIP u analizi podataka i izradi mi plakat kao uređivu Photoshop datoteku (.psd). Zadrži naslov, datum i mjesto kao uređivi tekst. Ilustraciju, logo i pozadinu stavi na zasebne slojeve da ih poslije mogu sam pomicati. Priloži i PNG pregled.

Preuzmi `.psd` i nastavi uređivati u **Photoshopu**. PSD možeš otvoriti i u PhotoCraftu, Affinityju ili Canvi. PNG služi za pregled, a `-source.zip` sačuvaj za novu verziju u ChatGPT-u.

## Quick start in English

1. Download `editable-psd.zip` and attach it to a new ChatGPT chat with Data Analysis.
2. Add a reference image or describe the poster you want. To try the tool first, attach the ZIP and ask for the built-in demo.
3. Copy the prompt below.

> Open the attached ZIP in Data Analysis and make my poster as an editable Photoshop file (.psd). Keep the headline, date, and venue as editable text. Put the illustration, logo, and background on separate layers so I can move them later. Include a PNG preview.

Download the `.psd` and continue editing in **Photoshop**. You can also open it in PhotoCraft, Affinity, or Canva. Use the PNG to preview it and keep the `-source.zip` to make another version in ChatGPT.

## ChatGPT prompts / Upiti za ChatGPT

<a name="hrvatski"></a>

<details open>
<summary><strong>16 gotovih upita na hrvatskom + testirani primjer</strong></summary>

U običnom razgovoru priloži `editable-psd.zip` i započni upit rečenicom „Otvori priloženi ZIP u analizi podataka i pokreni skriptu iz njega.” Ako je plugin već instaliran, odaberi **Editable PSD**. Za doradu prethodnog LayerRecast izvoza priloži i njegov `-source.zip`.

**Isprobaj postupak koji smo provjerili u stvarnom ChatGPT razgovoru i Canvi.**

> Pokreni ugrađeni župni demo iz priloženog LayerRecast ZIP-a. Naslov neka bude „Župni dan zajedništva”, a vrijeme 16:45. Izradi četiri formata — A3, A4, Instagram objavu 4:5 i Story 9:16. Zadrži uređive tekstne slojeve i zasebne ilustracije crkve i maslinove grančice. Daj mi jedan ZIP s četiri PSD-a i PNG pregledima, PDF za tisak za A3 i A4 ako je dostupan te zasebnu poveznicu za Instagram PSD da ga mogu otvoriti u Canvi.

| Što želiš | Kopiraj u ChatGPT |
| --- | --- |
| Isprobati demo | Pokreni ugrađeni demo i daj mi PSD, PNG pregled i ZIP s izvornim datotekama. Ispiši koji su slojevi uređivi. |
| Napraviti novi plakat | Napravi A4 plakat za župno druženje. Naslov, datum, vrijeme i mjesto stavi u zasebne uređive tekstne slojeve. Ilustraciju crkve i ukrase stavi na zasebne slojeve. Označi podatke koje još trebam potvrditi. |
| Dobiti paket za cijeli događaj | Iz priloženog briefa izradi A3, A4, Instagram objavu i Story. Prilagodi raspored svakom formatu i izvezi sve PSD-ove i PNG preglede u jedan ZIP. |
| Pripremiti PDF za tiskaru | Izvezi A3 RGB PDF za tisak s napustom od 3 mm na svim rubovima i oznakama reza. Provjeri dimenzije, stvarnu razlučivost slika i udaljenost teksta od reza. Priloži i uređivi PSD. |
| Izraditi seriju plakata iz CSV-a | Uzmi priloženi `-source.zip` kao predložak. Za svaki redak iz priloženog CSV-a napravi A4 i Instagram verziju. Poveži stupce s imenima slojeva i zadrži vrijednost iz predloška kad je ćelija prazna. Sve stavi u jedan ZIP. |
| Dodati QR za prijavu | Izradi QR od priložene poveznice i stavi ga na zaseban sloj. Očitaj QR iz izvezenih PNG-ova i PDF-ova te navedi koju si adresu očitao i u kojim datotekama. |
| Provjeriti čitljivost | Daj mi pregled plakata u veličini za mobitel. Označi sitan tekst, slab kontrast i tekst koji je smanjen radi uklapanja. Za tiskanu verziju označi i sadržaj preblizu reza. |
| Obnoviti plakat sa slike | Pretvori priloženi plakat u uređivi PSD. Prepiši tekst s dijakritičkim znakovima, obnovi pozadinu ispod starih slova i rekreiraj tekst kao uređive slojeve. Izdvoji logo i važne ilustracije gdje je to moguće. |
| Uvesti stranicu PDF-a | Pretvori drugu stranicu ovog PDF-a u PSD pri 144 PPI. Zadrži uređivi tekst gdje ga možeš prepoznati i reci što je ostalo spojeno u slici. |
| Uvesti SVG | Pretvori priloženi SVG u PSD. Zadrži podržani vidljivi tekst kao uređivi sloj i reci koji su grafički elementi postali pikseli. |
| Složiti gotove slike | Složi priložene slike u PSD ovim redom od dna prema vrhu: pozadina, ilustracija, logo. Sačuvaj prozirnost i nazovi svaki sloj. |
| Uzeti kadar iz videa | Izdvoji kadar na 8,5 sekundi i koristi ga kao pozadinu plakata. Dodaj naslov na zaseban uređivi sloj. |
| Ispraviti tekst | Otvori priloženi LayerRecast `-source.zip`. Promijeni vrijeme u `18:30`, zadrži ostale elemente i izvezi novu verziju. |
| Zamijeniti ilustraciju | Iz priloženog `-source.zip` napravi novu verziju i zamijeni sliku na sloju „Parish church illustration” priloženom slikom. Zadrži okvir, logotip i tekst. |
| Pripremiti za Canvu | Daj mi Instagram PSD kao zasebnu datoteku za izravan uvoz u Canvu. Ako je dostupan izvoz u PPTX, dodaj ga kao rezervu sa zasebnim tekstnim okvirima i slikama. |
| Provjeriti PSD | Pregledaj ovaj PSD. Ispiši dimenzije i nazive slojeva te reci koji su stvarno uređivi tekst, a koji su slike. |

U provjeri uživo uvezli smo Instagram PSD u Canvu, promijenili naslov i zasebno pomaknuli ilustraciju crkve. Canva je pri uvozu zamijenila font naslova, pa nakon uvoza provjeri širinu teksta i prijelome redaka.

</details>

<a name="english"></a>

<details open>
<summary><strong>16 copy-paste prompts in English + a tested example</strong></summary>

In an ordinary chat, attach `editable-psd.zip` and start with “Open the attached ZIP in Data Analysis and run the script inside it.” If the plugin is installed, select **Editable PSD**. To revise a previous LayerRecast export, attach its `-source.zip` as well.

**Try the workflow we tested in a live ChatGPT conversation and in Canva.**

> Run the built-in parish demo from the attached LayerRecast ZIP. Set the title to “Župni dan zajedništva” and the time to 16:45. Export four formats — A3, A4, a 4:5 Instagram post, and a 9:16 Story. Keep the text editable and the church and olive sprig on separate layers. Give me one ZIP with all four PSDs and PNG previews, A3 and A4 print PDFs if available, and a separate link to the Instagram PSD so I can open it in Canva.

| What you want | Copy into ChatGPT |
| --- | --- |
| Try the demo | Run the built-in demo and give me the PSD, PNG preview, and source ZIP. List the editable layers. |
| Create a new poster | Make an A4 poster for a parish gathering. Put the title, date, time, and venue in separate editable text layers. Put the church illustration and decorations on separate layers. Mark any details I still need to confirm. |
| Get a whole event pack | Make A3, A4, an Instagram post, and a Story from this brief. Adapt the layout for each format and give me all PSDs and PNG previews in one ZIP. |
| Prepare a print PDF | Export an A3 RGB print PDF with 3 mm bleed on every edge and crop marks. Check the dimensions, effective image resolution, and how far the text is from the trim. Include the editable PSD. |
| Generate recurring posters from a CSV | Use the attached `-source.zip` as the template. Make A4 and Instagram versions for every row of the attached CSV. Match columns to layer names and retain the template value for blank cells. Package all versions in one ZIP. |
| Add a registration QR | Make a QR code from the supplied URL and put it on its own layer. Read the QR back from the exported PNGs and PDFs. Report the decoded address and which files it was read from. |
| Check readability | Give me a phone-size preview. Flag small type, low contrast, and text that shrank to fit. In the print version, flag content too close to the trim. |
| Rebuild a flat poster | Rebuild this poster as an editable PSD. Transcribe the copy with its accents, clean the artwork where the old lettering appears, and recreate it as live text. Separate the logo and key illustrations where possible. |
| Import a PDF page | Convert page two of this PDF to a PSD at 144 PPI. Preserve supported text as editable type and tell me what remains merged into an image. |
| Import an SVG | Convert this SVG to a PSD. Keep supported visible text editable and tell me which artwork elements became pixels. |
| Stack prepared images | Assemble the attached images into a PSD from back to front: background, illustration, logo. Preserve transparency and name each layer. |
| Use a frame from a video | Extract the frame at 8.5 seconds and use it as the poster background. Add the headline as a separate editable text layer. |
| Revise the copy | Open the attached LayerRecast `-source.zip`. Change the time to `18:30`, keep the other elements, and export a new version. |
| Replace the illustration | Make a new version from the attached `-source.zip` and replace the image on the “Parish church illustration” layer with my attached image. Keep the existing frame, logo, and text. |
| Prepare a Canva import | Give me the Instagram PSD as a separate file for direct Canva import. If PPTX export is available, include it as a fallback with separate text boxes and images. |
| Check a PSD | Inspect this PSD. List its dimensions and layer names, and identify which layers are live text and which are images. |

In our live test, the imported Instagram PSD let us edit the headline and move the church illustration independently. Canva substituted the headline font during import, so check the text width and line breaks in the imported design.

</details>

## Dodatne upute / More details

<details>
<summary><strong>Instalacija plugina / Install the plugin</strong></summary>

**HR** Ako u ChatGPT radnom prostoru imaš dopuštenje za dodavanje dodataka, otvori **Admin console → Plugins → Add → Upload plugin** i učitaj `editable-psd.zip`. U novom razgovoru upiši `@` i odaberi **Editable PSD**.

**EN** In a ChatGPT workspace with plugin upload access, open **Admin console → Plugins → Add → Upload plugin** and upload `editable-psd.zip`. In a new chat, type `@` and select **Editable PSD**.

[Dodavanje plugina / Plugin uploads](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt#upload-or-update-a-plugin-zip-file) · [Prilaganje ZIP-a u razgovor / File uploads](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt)

</details>

<details>
<summary><strong>Otvaranje u Canvi, Affinityju i PhotoCraftu / Open in your editor</strong></summary>

| Alat / Editor | Hrvatski | English |
| --- | --- | --- |
| Photoshop / PhotoCraft | Otvori PSD. Odaberi tekstni sloj za uređivanje ili sloj ilustracije za pomicanje. | Open the PSD. Select a text layer to edit it or an illustration layer to move it. |
| Affinity | U **Settings → General** uključi **Import PSD text as text rather than bitmap** pa otvori PSD kroz **File → Open**. | Enable **Settings → General → Import PSD text as text rather than bitmap**, then use **File → Open** on the PSD. |
| Canva | Na računalu povuci PSD na početnu stranicu Canva.com. Provjeri fontove i prijelome redaka. Ako se elementi spoje, zatraži i PPTX za Canvu. | On desktop, drag the PSD onto the Canva homepage. Check fonts and line breaks. If elements come through merged, ask for a Canva PPTX too. |

Ručne izmjene nastavi u PSD-u koji si spremio u svom editoru. / Continue manual edits in the PSD you saved in your editor.

[Službene upute za Affinity / Affinity PSD guide](https://www.affinity.studio/blog/how-to-open-a-psd-file) · [Canva PSD](https://www.canva.com/help/ai-import/) · [Canva PPTX](https://www.canva.com/help/powerpoint-import/)

</details>

<a name="terminal-commands--naredbe-za-terminal"></a>

<details>
<summary><strong>Naredbe za terminal i ovisnosti / Terminal commands and dependencies</strong></summary>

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

</details>

<a name="poster-packs--paketi-plakata"></a>

<details>
<summary><strong>Paketi plakata, tisak, QR i CSV / Poster packs, print, QR, and CSV</strong></summary>

**HR** Iz jednog briefa dobiš zasebne uređive PSD-ove za A3, A4, Instagram objavu 4:5 i Story 9:16. `--print` dodaje RGB PDF za tiskaru s podesivim napustom i opcionalnim oznakama reza. `--preflight` daje pregled za mobitel i prijavljuje presitan tekst, slab kontrast, blizinu reza i nisku stvarnu razlučivost slika za tisak. `--qr` stavlja QR na zaseban sloj i uspoređuje očitanu poveznicu s onom koju si naveo. Uz `--csv` jedan redak predstavlja jedan događaj i može promijeniti tekst, sliku ili QR u istom predlošku.

**EN** Turn one brief into separate editable PSDs for A3, A4, an Instagram post, and a Story. `--print` adds an RGB print PDF with adjustable bleed and optional crop marks. `--preflight` gives you a phone preview and flags small type, low contrast, content near trim, and low effective print resolution. `--qr` places a QR on its own layer and compares the decoded link with your input. Use `--csv` to apply one row of text, images, and QR values per event to a reusable template.

```sh
python3 editable_psd.py --demo --formats a3 a4 instagram story --print --qr https://example.com/prijava --out output
python3 editable_psd.py poster.json --print --bleed-mm 3 --crop-marks --out output
python3 editable_psd.py poster.json --preflight --out output
python3 editable_psd.py design-source.zip --csv events.csv --formats a4 instagram --print --out output
```

[CSV examples, print settings, and QR checks / CSV primjeri, postavke tiska i provjera QR-a](skills/editable-psd/references/workflows.md#poster-packs-print-and-event-templates)

</details>

[Detaljan postupak i specifikacija slojeva / Detailed workflow and layer specification](skills/editable-psd/references/workflows.md)

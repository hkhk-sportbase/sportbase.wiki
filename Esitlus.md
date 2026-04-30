# Esitlus — screen record + YouTube

Salvestad ekraani, räägid peale, paned YouTube'i. **Pole esitlus klassis** — pole formaalne, pole vaja slaide ega "head päeva, mina olen..." tüüpi sissejuhatust.

**Max 3 min.** Lühike ja konkreetne.

> Pidžaama OK. "Öhh" OK. Koer taustal OK. Peamine on et **heli on kuulda** ja **ekraan näha**.

---

## Mida näidata ja rääkida (max 3 min)

Käid need läbi järjekorras, näitad ekraanil + räägid peale.

### 1. Tõestus et see on sinu töö (~15s)
- Terminalis: `whoami && hostname`
- Brauseris: oma GitHub repo URL
- "Mina olen [nimi], minu projekt on SportBase"

### 2. Töötav andmebaas (~30s)
- Ava terminal, käivita üks SQL päring (nt `SELECT * FROM kasutajad LIMIT 5;`)
- Räägi: mis tabelid sul on, mida see päring teeb

### 3. Süsteemidisain (~45s)
- Näita GitHubist: arhitektuur + võrgudiagramm
- Räägi: mis komponendid on, kuidas nad omavahel suhtlevad

### 4. Kasutajaliides (~30s)
- Näita: wireframe + kasutajalood
- Räägi: kes on kasutajad, mida nad süsteemiga teevad

### 5. Backup (~30s)
- Käivita backup skript terminalis
- Räägi: mis siin toimub, kuhu fail läheb

### 6. Refleksioon (~30s)
- Mis oli kõige raskem osa
- Mida õppisid

**Kokku ~3 min.** Ära mine üle 4 min.

---

## Kuidas salvestada

Vali endale sobiv:

**Windows 11** — `Win + Shift + R` (Snipping Tool)
**Windows 10** — `Win + G` (Xbox Game Bar) → Record
**Mac** — QuickTime Player → File → New Screen Recording
**Browseris** — [Loom](https://www.loom.com/) (vajab tasuta kontot)

⚠️ **Testi mikrofoni enne!** Salvesta 10 sek, kuula tagasi. Hääl pole kuulda → OS seadetes mikrofon ON.

---

## YouTube'i üles

1. [studio.youtube.com](https://studio.youtube.com/) → **Create → Upload videos**
2. Vali fail
3. Title: `SportBase — [sinu nimi]`
4. "Not made for kids" → Next → Next
5. **Visibility: Unlisted** ⚠️
   - Private = Maria ei näe ❌
   - Public = kogu maailm näeb ❌
   - **Unlisted = ainult lingi omanik näeb** ✅
6. **Publish** → kopeeri link

---

## Lingi panemine repo'sse

Loo fail `docs/esitlus.md`:

````markdown
# Esitlus

https://youtu.be/SINU_VIDEO_ID
````

GitHub teeb sellest klikitava lingi automaatselt.

### Video ID

URL'is `youtu.be/` järel olev osa, näiteks:
`https://youtu.be/`**`abc123XYZ`**

### Kui tahad pisipildi näha (valikuline)

````markdown
[![SportBase esitlus](https://img.youtube.com/vi/SINU_VIDEO_ID/0.jpg)](https://youtu.be/SINU_VIDEO_ID)
````

Asenda **`SINU_VIDEO_ID`** mõlemas kohas oma video ID-ga.

**Pane sama link ka Task 3 issue kommentaari** — koordinaator leiab kiiremini.

---

## KKK

**Pean nägu näitama?** — Ei, ainult ekraan + hääl.

**Pean ette valmistama mida öelda?** — Ei. Käi läbi 6 punkti üleval, räägi mida tegid.

**Tohib uuesti salvestada?** — Jah, nii palju kordi kui tahad. Lae üles ainult parim.

**Mis siis kui ma takerdun?** — Pole hullu. Hinga, jätka. Või salvesta uuesti.

**Liiga suur fail?** — YouTube võtab vastu, ära kompressi.

**Ei jõua täna 23:59-ks?** — Ava issue, lisa label `abi`, kommenteeri probleem.

---

📹 **Tähtaeg: 30.04.2026 23:59**

Jänni jäänud → ava issue, lisa label `abi`.

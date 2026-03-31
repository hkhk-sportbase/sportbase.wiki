# Õpilase juhend — SportBase

## Mis see projekt on?

HKHK tahab ehitada spordibaasi broneerimiskeskust. Sina:
1. **Ehitad päriselt:** Linux server + MySQL andmebaas + backup süsteem
2. **Kavandad dokumendina:** kogu süsteemidisain — arhitektuur, võrk, riistvara, UI, SLA — nagu päris pakkumine tellijale

---

## Kuidas töö käib

### 4 päeva, 3 taski päeva kohta

Iga hommik avanevad uue päeva taskid. Sul on 3 taski mis tuleb sel päeval ära teha ja commitida.

Iga taski struktuur:

| Osa | Mida teed |
|---|---|
| Loe | Otsid materjali wikist, allikatest, internetist |
| Tee | Praktiline ülesanne või dokumendi täitmine |
| Mõtle | Vastad küsimustele OMA projekti kohta |

### Päeva lõpus

- Push oma haru (branch) ja tee PR (paevX -> main)
- Kirjuta refleksioon Discussions'isse

### Vormid wikis

Iga dokumendi jaoks on wikis **tühi vorm** ja **näidislahendus**. Vorm ütleb ette mida dokument sisaldab.

---

## Hindamine

Iga aine: **A** / **Täienda** / **MA**

- **A** = checklist täidetud, "Mõtle" vastatud, tulemus sisukas
- **Täienda** = põhiasi olemas aga midagi puudu
- **MA** = tulemus puudub või vale

Parandamine: järgmine päev = 80%, ülejärgmine = 50%, 3+ päeva = 0%.

Detailsed kriteeriumid: [Rubriigid](Rubriigid)

---

## AI kasutamine

Loe [AI kasutamise juhend](AI_juhend) — seal on täpsed reeglid ja näited.

---

## Kui jääd kinni

1. Vaata wiki vormid ja näited — [Vormid](Home)
2. Vaata [Allikad](Allikad) — konkreetsed lingid
3. Proovi AI-d — vt [AI juhend](AI_juhend)
4. Küsi abi — loo oma repos uus **issue** labeliga `abi` (vt allpool)

### Kuidas abi küsida

1. Ava oma repo → **Issues** tab
2. **New issue**
3. Pealkiri: lühidalt mis probleem (nt "MySQL ei käivitu")
4. Kirjuta:
   - Mida proovisid
   - Mis veateade tuli
   - Mis sammu juures kinni jäid
5. Lisa label: **`abi`**
6. **Submit** — koordinaator saab automaatselt teavituse ja vastab

**NB:** "Ma ei saa hakkama" ei ole hea abipalve. Kirjuta konkreetselt mida tegid ja kus viga tekkis.

---

## Discussions

Sinu repos on **Discussions** tab kahe kategooriaga:

### Reflektsioonid
Iga päeva lõpus kirjuta lühike kokkuvõte:
1. Ava repo → **Discussions** → **New discussion** → kategooria: **Reflektsioonid**
2. Pealkiri: `Päev X refleksioon`
3. Kirjuta:
   - Mis said tehtud?
   - Mis oli raske?
   - Mis küsimused tekkisid?
   - Mida homme teistmoodi teeksid?

### Tagasiside
Siia kirjutavad **õpetajad** tagasisidet sinu töö kohta. Vaata seda pärast hindamist. Kui said "Täienda" — loe mis parandada ja tee ära.

---

## Kuidas sa tead kus sa oled?

Sinu **Issues** tab on sinu dashboard:
- **Avatud issue'd** = taskid mis on pooleli
- **Suletud issue'd** = taskid mis on tehtud
- Kui sulged issue → järgmine task avaneb automaatselt

Iga issue'l on **label** mis näitab mis ainega seotud (nt `andmebaasid`, `linux`).

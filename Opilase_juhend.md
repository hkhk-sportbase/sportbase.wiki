# Õpilase juhend — SportBase

## Mis see projekt on?

HKHK tahab ehitada spordibaasi broneerimiskeskust. Sina:
1. **Ehitad päriselt:** Linux server + MySQL andmebaas + backup süsteem
2. **Kavandad dokumendina:** arhitektuur, võrk, riistvara, UI, SLA — nagu päris pakkumine tellijale

---

## Kuidas töö käib

```mermaid
flowchart TD
    A["Repo luuakse\n(Classroom)"] --> B["Paev0 issue avaneb\n🔧 Git harjutus"]
    B --> C["Sulged issue"]
    C --> D["Päev 1 Task 1 avaneb automaatselt"]
    D --> E["Teed → commitid → sulged"]
    E --> F["Task 2 avaneb automaatselt"]
    F --> G["Task 3 avaneb automaatselt"]
    G --> H["Sulged Task 3"]
    H --> I["💬 Päev lõpetatud!\nOotad koordinaatorit"]
    I --> J["Järgmisel hommikul\nkoordinaator avab Päev 2"]
    J --> K["Päev 2 → Päev 3 → Päev 4\nsama loogika"]
```

Iga task sisaldab:

| Osa | Mida teed |
|---|---|
| **Miks see vajalik on** | Kontekst — miks see osa on oluline |
| **Kust abi leiad** | Wikist, allikatest, internetist |
| **Mida esitad** | Checklist — täpselt mis fail ja mis sisu |
| **Mõtle** | Vastad küsimustele OMA projekti kohta |

---

## Kui jääd kinni

```mermaid
flowchart TD
    A["🤔 Jäin kinni"] --> B["Vaata wiki vormid ja näited"]
    B --> C{"Leidsin vastuse?"}
    C -- Jah --> D["✅ Jätkan"]
    C -- Ei --> E["Vaata Allikad — konkreetsed lingid"]
    E --> F{"Leidsin?"}
    F -- Jah --> D
    F -- Ei --> G["Proovi AI-d\nvt AI juhend"]
    G --> H{"Leidsin?"}
    H -- Jah --> D
    H -- Ei --> I["Loo issue labeliga 'abi'\nKoordinaator saab teavituse"]
```

**Hea abipalve:**
```
Pealkiri: MySQL ei käivitu
Mida proovisin: sudo systemctl start mysql
Veateade: Job failed. See status: systemctl status mysql
Samm: Juhend_linux, samm 4
```

---

## Hindamine

| Hinne | Mida tähendab |
|---|---|
| **A** | Checklist täidetud, "Mõtle" vastatud, tulemus sisukas |
| **Täienda** | Põhiasi olemas aga midagi puudu |
| **MA** | Tulemus puudub või vale |

Parandamine: järgmine päev = 80%, ülejärgmine = 50%, 3+ päeva = 0%.

> [!TIP]
> **Oma lahendus = tugevam tulemus.** Wikis olevad vormid on näidised — neid EI pea kasutama. Tee oma formaadis, oma diagrammiga, oma struktuuriga. Põhjenda oma valikuid. See on see, mida päris tööl oodatakse.

Detailsed kriteeriumid: [Rubriigid](Rubriigid)

---

## AI kasutamine

Loe [AI kasutamise juhend](AI_juhend) — täpsed reeglid ja näited.

---

## Refleksioon

Iga taski lõpus, enne issue sulgemist — kirjuta **kommentaar** sellele issue'le:

1. 🔗 Link failile mida loid (nt `paev1/task1_spordibaasi_analyys.md`)
2. 📝 Vastus kolmele küsimusele:
   - Mis said tehtud?
   - Mis oli raske?
   - Mida homme teistmoodi?

> [!NOTE]
> Kommentaar on **privaatne** — nähtav ainult sulle ja õpetajale. Kui sulgad issue ilma kommentaarita, avatakse see automaatselt uuesti.

**Tagasiside** — õpetajad saadavad tagasiside eraldi issue'na. Kui said "Täienda" — loe mis parandada.

---

## Pingirida

Avalik pingirida on [sportbase → Discussions → Pingirida](https://github.com/hkhk-sportbase/sportbase/discussions). Uuendatakse iga tööpäev kell 15:00.

Nimed on pseudonüümid — sa tead enda oma, teised ei tea. Enda pseudonüüm on kirjas sinu esimese issue kommentaaris.

---

## Sinu dashboard

**Issues tab:**
- 🟢 **Avatud** = taskid mis on pooleli
- ✅ **Suletud** = taskid mis on tehtud
- Iga issue'l on **label** mis näitab mis ainega seotud (`andmebaasid`, `linux`, ...)

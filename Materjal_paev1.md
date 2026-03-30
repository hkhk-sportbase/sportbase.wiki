# Päev 1: Analüüs ja planeerimine — õppematerjal

## Mis on nõuete analüüs?

Enne kui hakkad midagi ehitama, pead teadma MIDA sa ehitad. Nõuete analüüs tähendab: uuri välja mis andmeid süsteem haldab, kes seda kasutavad ja mida nad seal teevad.

Meie puhul: HKHK tahab broneerimiskeskust. Sa pead välja uurima mis spordialad on, mis ruumid on, kes kasutavad ja kuidas nad broneerivad.

**Kuidas seda tehakse:**
- Mine allikale (HKHK koduleht) ja kogu andmed kokku
- Grupeeri andmed: inimesed, asjad, tegevused
- Mõtle mis seosed nende vahel on

---

## Mis on andmemudel (ERD)?

ERD (Entity-Relationship Diagram) on joonis mis näitab:
- Mis **tabelid** (entities) sul on — nt spordialad, ruumid, treenerid
- Mis **väljad** igal tabelil on — nt nimi, telefon, email
- Mis **seosed** tabelite vahel on — nt üks treener viib läbi mitu treeningut

**Mõtle nii:** ERD on nagu maja plaan. Ilma plaanita ehitad seina valesse kohta.

### Terminid

- **PK (Primary Key)** — unikaalne tunnus mis eristab iga rida. Tavaliselt `id` (number mis kasvab automaatselt)
- **FK (Foreign Key)** — viide teise tabeli PK-le. See loob seose kahe tabeli vahel
- **1:N (üks-mitmele)** — üks treener viib läbi mitu treeningut
- **M:N (mitu-mitmele)** — üks treening on mitu osalejat JA üks osaleja käib mitmel treeningul. See vajab vahetabelit (nt "broneeringud")

### Mermaid süntaks

GitHubis saad ERD joonistada otse markdown failiga — Mermaid süntaksiga:

```mermaid
erDiagram
    treenerid ||--o{ treeningud : "viib läbi"
    ruumid ||--o{ treeningud : "toimub"
    treenerid {
        int id PK
        varchar nimi
        varchar telefon
    }
```

See renderib GitHubis automaatselt joonisena. Rohkem: https://mermaid.js.org/syntax/entityRelationshipDiagram.html

---

## Mis on kasutajalood?

Kasutajalugu (user story) kirjeldab kes kasutab süsteemi ja mida ta vajab:

**Formaat:** "Mina kui [roll] tahan [tegevust], et [põhjus]."

**Näited:**
- "Mina kui õpilane tahan näha nädala treeningute ajakava, et valida endale sobiv aeg."
- "Mina kui treener tahan näha kes on treeningule registreerunud, et teada mitu inimest tuleb."
- "Mina kui admin tahan lisada uusi spordialasid, et süsteemi ajakohasena hoida."

Hea kasutajalugu on **testitav** — hiljem saad kontrollida kas süsteem seda päriselt teeb.

---

## Mis on wireframe?

Wireframe on kasutajaliidese kavand — näitab kus mis elemendid lehel on. See EI OLE valmis disain — pole värve, fonte ega ilusaid pilte. Ainult kastid ja tekst.

**Miks seda vaja on:** Enne koodi kirjutamist pead teadma mida kasutaja ekraanil näeb. Wireframe on odav viis seda katsetada — muuta wireframe'i on palju lihtsam kui muuta valmis veebilehte.

**Tööriistad:**
- Figma (figma.com) — tasuta, brauseris
- diagrams.net — tasuta, brauseris
- Paber + pliiats — pildista ja salvesta docs/ kausta

**Minimaalsed vaated:** avaleht, ajakava, broneerimine, minu broneeringud, admin paneel.

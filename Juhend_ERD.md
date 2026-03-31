# Juhend: Andmemudel ja ERD

## Mis see on

Andmemudel on sinu andmebaasi joonis. Nagu maja joonis näitab kus on seinad, uksed ja aknad — andmemudel näitab mis tabelid sul on, mis andmed neis on ja kuidas nad omavahel seotud on.

ERD (Entity-Relationship Diagram) on selle joonise vorming. Sa joonistad selle Mermaid süntaksiga otse GitHubis.

## Miks see oluline on

Kui hakkad andmebaasi ehitama ilma mudelita, siis:
- unustad tabeleid
- teed valesid seoseid
- pead hiljem kõik ümber tegema

5 minutit joonistamist säästab 2 tundi parandamist.

## Põhimõisted

### Tabel (entity)

Tabel hoiab ühte tüüpi andmeid. Näiteks "spordialad" tabel hoiab kõiki spordialasid.

Igal tabelil on:
- Nimi (nt "spordialad")
- Väljad ehk veerud (nt "id", "nimi", "kirjeldus")
- Primaarvõti (PK) — unikaalne number mis eristab iga rida (tavaliselt "id")

### Seos (relationship)

Seos näitab kuidas tabelid on omavahel ühendatud.

Üks-mitmele (1:N): Üks spordiala võib omada mitut treeningut, aga iga treening kuulub ühele spordialale. Näiteks korvpallil on 3 treeningut nädalas — kõik viitavad samale spordialale.

Mitu-mitmele (M:N): Üks õpilane võib käia mitmel treeningul ja ühel treeningul võib olla mitu õpilast. Seda seost ei saa otse teha — vaja on vahetabelit (nt "broneeringud").

### Võõtisvõti (FK — Foreign Key)

Võõtisvõti on väli mis viitab teise tabeli primaarvõtmele. See loob seose tabelite vahel.

Näiteks tabelis "treeningud" on väli "spordiala_id" mis viitab tabelile "spordialad" — see tähendab et iga treening on seotud ühe spordialaga.

## Kuidas ERD joonistada

### Samm 1: Nimeta tabelid

Võta oma spordibaasi analüüs (task 1) ja mõtle: mis tüüpi andmeid on?

- Spordialad (korvpall, ujumine, jooga...)
- Ruumid (suur saal, jõusaal, ujula...)
- Treenerid (kes juhendavad)
- Treeningud (millal, kus, mis spordiala)
- Kasutajad (õpilased, treenerid, adminid)
- Broneeringud (kes on millisele treeningule registreerunud)

### Samm 2: Lisa väljad igale tabelile

Iga tabeli kohta mõtle: mis andmeid selle asja kohta hoitakse?

Näiteks "spordialad":
- id (number, unikaalne)
- nimi (tekst, nt "Korvpall")
- kirjeldus (pikk tekst)

### Samm 3: Määratle seosed

Küsi endalt:
- "Kas ühel spordialal võib olla mitu treeningut?" Jah -> 1:N
- "Kas üks õpilane võib käia mitmel treeningul?" Jah -> M:N (vahetabel)
- "Kas üks treening toimub mitmes ruumis korraga?" Ei -> 1:N (ruum -> treening)

### Samm 4: Joonista Mermaid süntaksiga

Loo fail docs/erd.md ja kirjuta sinna Mermaid kood. GitHub renderib selle automaatselt jooniseks.

## Mermaid süntaksi juhend

Mermaid ERD kirjutatakse nii:

```
erDiagram
    TABELI_NIMI {
        andmetuup valja_nimi PK "kommentaar"
        andmetuup valja_nimi FK
        andmetuup valja_nimi
    }
```

Seosed:
```
TABEL1 ||--o{ TABEL2 : "selgitus"
```

Seoste sümbolid:
- `||` = täpselt üks (1)
- `o{` = null või mitu (0..N)
- `|{` = üks või mitu (1..N)

Ehk `||--o{` tähendab "üks mitmele" (1:N).

## Näide — SportBase ERD

```mermaid
erDiagram
    spordialad {
        int id PK
        varchar nimi
        text kirjeldus
    }

    ruumid {
        int id PK
        varchar nimi
        int mahutavus
        text varustus
    }

    treenerid {
        int id PK
        varchar nimi
        varchar telefon
        varchar email
    }

    treeningud {
        int id PK
        int spordiala_id FK
        int ruum_id FK
        int treener_id FK
        time algus
        time lopp
        int max_osalejad
        varchar nadalapaev
    }

    kasutajad {
        int id PK
        varchar nimi
        varchar email
        varchar roll
    }

    broneeringud {
        int id PK
        int treening_id FK
        int kasutaja_id FK
        datetime broneeringu_aeg
        varchar staatus
    }

    spordialad ||--o{ treeningud : "ühel spordialal mitu treeningut"
    ruumid ||--o{ treeningud : "ühes ruumis mitu treeningut"
    treenerid ||--o{ treeningud : "ühel treeneril mitu treeningut"
    treeningud ||--o{ broneeringud : "ühele treeningule mitu broneeringut"
    kasutajad ||--o{ broneeringud : "üks kasutaja mitu broneeringut"
```

## Levinud vead

1. Puudub primaarvõti (PK) — iga tabelis PEAB olema id väli
2. Puudub võõtisvõti (FK) — kui tabelid ei viita üksteisele, nad ei ole seotud
3. M:N seos ilma vahetabelita — sa EI SAA otse ühendada õpilast ja treeningut, vaja on vahetabelit (broneeringud)
4. Vale andmetüüp — kuupäev peaks olema DATE mitte VARCHAR, number peaks olema INT mitte VARCHAR

## Kontroll-küsimused

Enne kui edasi lähed:
- Kas igal tabelil on PK?
- Kas iga FK viitab olemasolevale tabelile?
- Kas kõik Task 1 andmed mahuvad sinu tabelitesse?
- Kas Mermaid renderib GitHubis? (pusha ja vaata)

## Allikad

- Mermaid ER diagram docs: https://mermaid.js.org/syntax/entityRelationshipDiagram.html
- W3Schools SQL: https://www.w3schools.com/sql/
- AI prompt: "Selgita mis vahe on 1:N ja M:N seosel andmebaasis, too näide broneerimissüsteemist"

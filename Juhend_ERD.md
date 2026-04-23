# Juhend: Andmemudel ja ERD

## Mis see on

Andmemudel on sinu andmebaasi joonis. Nagu maja joonis näitab kus on seinad, uksed ja aknad — andmemudel näitab mis tabelid sul on, mis andmed neis on ja kuidas nad omavahel seotud on.

ERD (Entity-Relationship Diagram) on selle joonise vorming. Sa joonistad selle Mermaid süntaksiga otse GitHubis.

> [!TIP]
> **[Mermaid Live Editor](https://mermaid.live/)** — kirjutad koodi vasakul, näed joonist paremal kohe. Kasuta seda enne GitHubi pushimist — nii näed kohe kas koodis on viga.

## Miks see oluline on

Kui hakkad andmebaasi ehitama ilma mudelita, siis:
- unustad tabeleid
- teed valesid seoseid
- pead hiljem kõik ümber tegema

5 minutit joonistamist säästab 2 tundi parandamist.

## Põhimõisted

### Tabel (entity)

Tabel hoiab ühte tüüpi andmeid. Näiteks lillede poe süsteemis on tabel "lilled" mis hoiab kõiki lilli.

Igal tabelil on:
- Nimi (nt "lilled")
- Väljad ehk veerud (nt "id", "nimi", "hind")
- Primaarvõti (PK) — unikaalne number mis eristab iga rida (tavaliselt "id")

### Seos (relationship)

Seos näitab kuidas tabelid on omavahel ühendatud.

**Üks-mitmele (1:N):** Üks klient võib teha mitu tellimust, aga iga tellimus kuulub ühele kliendile. Näiteks Mariel on 3 tellimust — kõik viitavad samale kliendile.

**Mitu-mitmele (M:N):** Üks klient võib tellida mitut sorti lilli ja ühte lille võivad tellida mitmed kliendid. Seda seost ei saa otse teha — vaja on vahetabelit (nt "tellimuse_read").

### Võõrvõti (FK — Foreign Key)

Võõrvõti on väli mis viitab teise tabeli primaarvõtmele. See loob seose tabelite vahel.

Näiteks tabelis "tellimused" on väli "klient_id" mis viitab tabelile "kliendid" — see tähendab et iga tellimus on seotud ühe kliendiga.

## Kuidas ERD joonistada — 4 sammu

### Samm 1: Nimeta tabelid

Mõtle: mis tüüpi andmeid on vaja hoida? Lillede poes näiteks:

- Lilled (mis lilli müüakse)
- Kliendid (kes ostavad)
- Tellimused (mis osteti, millal)

### Samm 2: Lisa väljad igale tabelile

Iga tabeli kohta mõtle: mis andmeid selle asja kohta hoitakse?

Lillede poes, näiteks tabel "lilled":
- id (number, unikaalne)
- nimi (tekst, nt "Roos")
- hind (number)
- laos_kogus (number)

### Samm 3: Määratle seosed

Küsi endalt (lillede poe näitel):
- "Kas ühel kliendil võib olla mitu tellimust?" Jah → 1:N
- "Kas ühes tellimuses võib olla mitut sorti lilli?" Jah → M:N (vahetabel!)

### Samm 4: Joonista Mermaid süntaksiga

**Kõige kiirem töövoog:**

1. Ava [Mermaid Live Editor](https://mermaid.live/)
2. Kirjuta kood vasakusse paneeli → näed joonist paremal kohe
3. Kui joonis on õige, kopeeri kood enda faili `docs/erd.md`
4. Pusha GitHubi — GitHub renderib selle automaatselt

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

## Näide — Lillede poe ERD

Lillede poel on:
- Lilled (roos, tulp, päevalill...)
- Kliendid (kes ostavad)
- Tellimused (kes mida ostis)

```mermaid
erDiagram
    lilled {
        int id PK
        varchar nimi
        decimal hind
        int laos_kogus
    }

    kliendid {
        int id PK
        varchar nimi
        varchar email
        varchar telefon
    }

    tellimused {
        int id PK
        int klient_id FK
        date kuupaev
        varchar staatus
    }

    tellimuse_read {
        int id PK
        int tellimus_id FK
        int lill_id FK
        int kogus
    }

    kliendid ||--o{ tellimused : "ühel kliendil mitu tellimust"
    tellimused ||--o{ tellimuse_read : "ühes tellimuses mitu rida"
    lilled ||--o{ tellimuse_read : "ühte lille mitmes tellimuses"
```

**Mida siin tähele panna:**
- Igal tabelil on `id PK`
- `klient_id FK` viitab tabelile `kliendid`
- Klient ↔ Lill on M:N seos → vahetabel `tellimuse_read`

## Levinud vead

1. **Puudub primaarvõti (PK)** — iga tabelis PEAB olema id väli
2. **Puudub võõrvõti (FK)** — kui tabelid ei viita üksteisele, nad ei ole seotud
3. **M:N seos ilma vahetabelita** — kui kaks asja on omavahel "mitu-mitmele" seoses, vaja on vahetabelit
4. **Vale andmetüüp** — kuupäev peaks olema DATE mitte VARCHAR, number peaks olema INT mitte VARCHAR

## Kontroll-küsimused

Enne kui edasi lähed:
- Kas igal tabelil on PK?
- Kas iga FK viitab olemasolevale tabelile?
- Kas Mermaid renderib GitHubis? (pusha ja vaata)

## Allikad

- [Mermaid Live Editor](https://mermaid.live/) — kirjuta kood, näed joonist kohe
- [Mermaid ER diagram docs](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) — süntaks
- [W3Schools SQL](https://www.w3schools.com/sql/)
- AI prompt: "Selgita mis vahe on 1:N ja M:N seosel andmebaasis, too näide broneerimissüsteemist"

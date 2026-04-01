# ERD — andmemudeli vorm

## Mis see on
ERD (Entity-Relationship Diagram) on sinu andmebaasi arhitektuurijoonis. Näitab tabelid, väljad ja seosed.

## Kuidas teha
1. Loo fail `docs/erd.md`
2. Kirjuta Mermaid süntaksiga ERD kood (vt [Juhend_ERD](Juhend_ERD))
3. Testi: [mermaid.live](https://mermaid.live/) — näed joonist kohe
4. Push GitHubi — GitHub renderib Mermaid koodi automaatselt jooniseks

## Tühi vorm — täida ise

```
erDiagram
    ESIMENE_TABEL {
        int id PK
        varchar nimi
    }

    TEINE_TABEL {
        int id PK
        int esimene_id FK
        varchar kirjeldus
    }

    ESIMENE_TABEL ||--o{ TEINE_TABEL : "seos"
```

**Sinu ülesanne:**
1. Nimeta tabelid oma analüüsi põhjal (Task 1)
2. Lisa väljad igale tabelile
3. Joonista seosed

## Näide — Lillede poe ERD

> [!WARNING]
> See näide on **lillede poe** kohta — mitte spordibaasi kohta. Spordibaasi ERD pead ise joonistama!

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

## Enne esitamist — kontrolli ennast

- Kas SINU tabelid tulevad SINU Task 1 analüüsist?
- Kas iga kasutajalugu (Task 3) on andmebaasiga teostatav?
- Kas igal tabelil on PK?
- Kas FK-d viitavad õigetele tabelitele?
- Kas Mermaid renderib GitHubis? (pusha ja vaata)

## Allikad
- [Mermaid ER diagram docs](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- [mermaid.live](https://mermaid.live/) — testi koodi enne pushimist
- [mermaidviewer.com](https://mermaidviewer.com) — teine vaatamisvõimalus
- [Juhend_ERD](Juhend_ERD) — põhjalik ERD õpetus

# ERD — andmemudeli vorm

## Mis see on
ERD (Entity-Relationship Diagram) on sinu andmebaasi arhitektuurijoonis. Näitab tabelid, väljad ja seosed.

## Kuidas teha
1. Loo fail `docs/erd.md`
2. Kirjuta Mermaid süntaksiga ERD kood (vt [Juhend_ERD](Juhend_ERD))
3. Push GitHubi — GitHub renderib Mermaid koodi automaatselt jooniseks

**NB!** Rubriik nõuab ERD-d **Mermaid formaadis** mis renderib GitHubis. Diagrams.net asemel kasuta Mermaid süntaksit.

## Minimaalsed tabelid
- **spordialad** (id, nimi, kirjeldus)
- **ruumid** (id, nimi, mahutavus, varustus)
- **treenerid** (id, nimi, telefon, email)
- **treeningud** (id, spordiala_id, ruum_id, treener_id, algus, lõpp, max_osalejad)
- **kasutajad** (id, nimi, roll, email)
- **broneeringud** (id, treening_id, kasutaja_id, broneeringu_aeg, staatus)

## Seosed
- spordiala 1:N treeningud (üks spordiala, mitu treeningut)
- ruum 1:N treeningud (üks ruum, mitu treeningut)
- treener 1:N treeningud
- treening M:N kasutaja (läbi broneeringud tabeli)

## Näide — Mermaid ERD

> See on näide mõtlemisprotsessist, mitte kopeeritav lahendus. SINU tabelid peavad tulema SINU analüüsist.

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

## Enne esitamist — kontrolli ennast

- Kas SINU tabelid tulevad SINU Task 1 analüüsist? (mitte siit näitest)
- Kas iga kasutajalugu on andmebaasiga teostatav? (võrdle Task 3 kasutajalugudega)
- Kas sul on tabel mida näites POLE aga sinu süsteem vajab?
- Põhjenda: miks just NEED tabelid? Kirjuta 2-3 lauset oma taski faili

## Allikad
- [Mermaid ER diagram docs](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- [Juhend_ERD](Juhend_ERD) — põhjalik ERD õpetus
- AI prompt: "Selgita mis vahe on 1:N ja M:N seosel andmebaasis, too näide broneerimissüsteemist"

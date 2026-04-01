# Spordibaasi analüüsi vorm

> [!NOTE]
> Loe esmalt: [Juhend_systeemidisain](https://github.com/hkhk-sportbase/sportbase/wiki/Juhend_systeemidisain) — kuidas süsteemi analüüsida

Enne andmebaasi tegemist pead teadma: **mis on selles süsteemis, mida peab haldama?**

---

## Näide — Lillede poe süsteemi analüüs

> [!WARNING]
> See on LILLEDE POE näide — et näidata kuidas mõelda. Spordibaasi andmed pead ise koguma!

Lillede poes broneeritakse lilleseadeid (nt pulmasüsteem, matusepärg). Süsteem peab teadma: mis lilli on saadaval, kes tellimuse tegi, mis kuupäevaks valmis peab olema.

### Spordialad → Lillede poel: tooteliigid

| # | Tooteliik | Kirjeldus | Ruum | Kordade arv nädalas | Max kogus | Vastutaja |
|---|---|---|---|---|---|---|
| 1 | Pulmalilled | Romantiline kujundus | Töötuba | tellimuspõhine | 5 tellimust/päev | Florist A |
| 2 | Matusepärjad | Ametlik stiil | Lao ruum | tellimuspõhine | 10/päev | Florist B |
| 3 | Sünnipäevakimbud | Värviline, kiire tootmine | Töötuba | 20/päev | piiramata | Florist A |

*Kuidas florist mõtles: ta läks töötuppa ja küsis: mis tellimusi tuleb? Mis sagedusega? Kes teeb?*

### Ruumid → Lillede poel: tööruumid

| # | Ruum | Mahutavus | Varustus | Märkused |
|---|---|---|---|---|
| 1 | Töötuba | 3 florist korraga | lõikelauad, vesi, tööriistad | peamine töökoht |
| 2 | Külmhoidla | 500 kimpu | külmutusriiulid, temp kontroll | lilled vajavad 4°C |
| 3 | Kassaruum | 2 klienti korraga | kassaaparaat, istmed | kliendid ei pääse lattu |

*Kuidas florist mõtles: ta vaatas füüsiliselt üle — mis ruumid meil on? Mis nendes tehakse?*

### Kasutajad → Lillede poel: rollid

| Roll | Mida teeb süsteemis | Mitu sellist kasutajat umbes |
|---|---|---|
| Klient | Teeb tellimuse, vaatab staatust | kuni 50/päev |
| Florist | Võtab tellimused töösse, märgib valmis | 3 |
| Admin | Haldab toodete nimekirja, hindasid, aruandeid | 1 |

*Kuidas florist mõtles: kes kasutab süsteemi? Kes on "tarbija", kes "töötegija", kes "haldur"?*

---

## Sinu ülesanne — täida ise

> Küsi Kasparilt, vaata HKHK veebilehte, küsi kaasõpilaselt kes käib trennis.

### Spordialad

| # | Spordiala | Kirjeldus | Ruum | Kordade arv nädalas | Max osalejaid | Treener |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |

*Vähemalt 5 spordiala. Allikas: HKHK veebileht / Kaspar / oma kogemus*

### Ruumid

| # | Ruum | Mahutavus | Varustus | Märkused |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

### Kasutajad

| Roll | Mida teeb süsteemis | Mitu sellist kasutajat umbes |
|---|---|---|
| Treener | | |
| Õpilane | | |
| Admin | | |

**Põhjenda (2-3 lauset):** Miks just NEED spordialad? Kust said andmed?

---

## Mõtle

- Kust saad päris andmed? (mitte väljamõelda)
- Kas kõik spordialad vajavad broneerimist? Mis siis kui treening on avatud — ei broneeri?
- Kas mõni treener juhendab mitut spordiala? Kuidas see ERD-s kajastub?

## Allikad

- HKHK koduleht — spordibaasi info
- Küsi Kasparilt — tegelikud spordialad, ruumid, treenerid
- AI prompt: "Mis küsimusi peaks küsima enne broneerimissüsteemi andmebaaside kavandamist?"

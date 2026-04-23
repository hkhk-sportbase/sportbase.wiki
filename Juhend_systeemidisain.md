# Süsteemidisain — miks ja kuidas?

> Sa oled IT spetsialist. Sinu töö ei ole lihtsalt koodi kirjutada — sinu töö on **lahendada inimeste probleeme** tehnoloogiaga. See juhend selgitab kuidas professionaal sellele läheneb.

> [!WARNING]
> Kõik näited on **lillede poe** kohta — et näidata kuidas süsteemidisain käib. Spordibaasi pead ise lahendama!

---

## 1. Miks me ei alusta kohe koodiga?

Kujuta ette: tellija ütleb "tee meile veebileht". Sina avad kohe VS Code ja hakkad kirjutama. Kuu aega hiljem näitad tulemust — tellija ütleb: "aga meil oli vaja hoopis broneerimissüsteemi, mitte lihtsalt infoleht."

Kuu aega raisatud.

**Professionaal teeb esmalt uuringu:**

```mermaid
flowchart LR
    A["❓ Tellija ütleb:\n'tee meile midagi'"] --> B["🔍 Uuring\nKes kasutab?\nMida vajab?"]
    B --> C["📋 Nõuded\nkasutajalood\nandmemudel"]
    C --> D["✏️ Disain\narhitektuur\nwireframe"]
    D --> E["💻 Ehitamine\nserver\nandmebaas\nkood"]
    E --> F["✅ Toimiv\nsüsteem"]

    style A fill:#f9d0c4
    style F fill:#c5e8c5
```

Uuringuta ehitad valesti. Uuringuga ehitad õigesti — esimest korda.

---

## 2. Viis asja, mida igal süsteemil peab olema

Iga töötav süsteem vajab viit põhikomponenti. Kui üks puudu, ei tööta.

| # | Komponent | Mida teeb | Lillede poe näide |
|---|---|---|---|
| 1 | **Koht, kus andmed elavad** | Hoiab kasutajate, toodete, tellimuste info | MySQL andmebaas |
| 2 | **Viis, kuidas kasutaja süsteemiga räägib** | Ekraan/liides, mille kaudu inimene klõpsab ja sisestab | Veebiliides brauseris |
| 3 | **Koht, kus see kõik jookseb** | Server — arvuti, mis hoiab tarkvara töös | Linux VM |
| 4 | **Kes pääseb ligi, kes mitte** | Tulemüür + kasutajate rollid (admin / klient) | UFW + MySQL kasutajad |
| 5 | **Mis juhtub kui midagi puruneb** | Backup — kui server sureb, andmed pole kadunud | mysqldump + cron |

**Sinu ülesanne Päev 3 task 1-s:** joonista oma spordibaasi süsteemi kohta need viis asja kastidesse ja näita noolega, kes kellega räägib.

---

## 3. Kes kasutab süsteemi?

Lillede poel on **kolm erinevat kasutajat**. Igaühel on erinevad vajadused.

```mermaid
flowchart TD
    S["🌸 Lillede pood"]

    S --> T["🧑‍🌾 Florist\nlisab uusi lilli\nvaatab tellimusi\nmärgib tehtuks"]
    S --> O["👤 Klient\nvaatab kataloogi\ntellib lilli\njälgib oma tellimust"]
    S --> A["👩‍💼 Admin\nhaldab tooteid\nvaatab statistikat\nmuudab hindu"]
```

**Miks see oluline on?**
Florist ei vaja sama ekraani mis klient. Admin vajab hoopis teistsugust vaadet. Kui seda ei mõtle läbi enne ehitamist — teed ühe ekraani mis ei sobi kellelegi hästi.

**Sinu ülesanne:** tee sama analüüs spordibaasi kohta. Kes on sinu süsteemi kolm kasutajat? Mida igaüks teeb?

---

## 4. Kasutaja vajadusest → andmebaasini

Vaata kuidas üks lihtne vajadus muutub andmebaasi tabeliks.

```mermaid
flowchart TD
    A["👤 Klient ütleb:\n'Tahan tellida lilli'"] --> B["📝 Kasutajalugu:\nMina kui klient tahan\ntellida lilli veebist,\net ei pea poodi kohale tulema"]
    B --> C["🤔 Mida süsteem\npeab teadma?"]
    C --> D["📊 Andmed:\n- mis klient?\n- mis lill?\n- mitu tükki?\n- mis kuupäev?"]
    D --> E["🗃️ ERD tabelid:\nkliendid, lilled,\ntellimused, tellimuse_read"]
    E --> F["💾 SQL:\nINSERT INTO tellimused...\nINSERT INTO tellimuse_read..."]
```

**Sinu ülesanne:** tee sama analüüs spordibaasi kohta. Mis kasutajalood sul on → mis andmeid vajad → mis tabelid?

Iga kasutajalugu → andmed mida vajad → tabel andmebaasis. See on süsteemidisaini tuum.

---

## 5. Süsteemi suur pilt — viis komponenti koos

Kui sa paned viis komponenti (punkt 2) kokku, näeb lillede poe süsteem välja nii:

```mermaid
flowchart LR
    subgraph Kasutaja["💻 Kasutaja seade"]
        B["Brauser"]
    end

    FW["🛡️ Tulemüür\nport 22, 443, 3306"]

    subgraph Server["🖥️ Linux server (VM)"]
        W["Veebiliides"]
        M["🗄️ MySQL andmebaas"]
    end

    BK["💾 Backup\nöine mysqldump"]

    B -->|"HTTPS port 443"| FW
    FW --> W
    W -->|"SQL päring"| M
    M -.->|"igaöine varundus"| BK
```

**Mida siin tähele panna:**
- **5 komponenti** on näha: kasutaja (brauser), veebiliides, andmebaas, tulemüür, backup
- **Iga nool** ütleb, mida see suhtlus teeb (HTTPS, SQL päring, varundus)
- **Server hoiab** veebiliidest ja andmebaasi — see on füüsiline koht

**Sinu ülesanne Päev 3 task 1-s:** joonista oma versioon sellest pildist — aga **spordibaasi kohta**. Ei pea olema ilus. Peab näitama, et sa oled mõelnud läbi, kuidas viis komponenti kokku käivad.

---

## 6. Kuidas see kõik kokku käib?

```mermaid
flowchart TD
    P1["📅 Päev 1\nUuring + disain"]
    P2["📅 Päev 2\nEhitamine"]
    P3["📅 Päev 3\nSüsteem tervikuna"]
    P4["📅 Päev 4\nDokumentatsioon"]

    P1 --> |"ERD → SQL"| P2
    P2 --> |"server + andmebaas → arhitektuur"| P3
    P3 --> |"kõik kokku → kirjeldus"| P4

    P1 --- A["✏️ Spordibaasi analüüs\nKasutajalood\nWireframe + värvid\nERD"]
    P2 --- B["🖥️ Linux server\nMySQL andmebaas\nRiistvara pakkumine"]
    P3 --- C["🌐 Arhitektuuriskeem\nVõrgudiagramm\nAndmeanalüüs + backup"]
    P4 --- D["📄 Kasutajajuhend\nTehniline kirjeldus\nInglise README"]
```

Iga päev kasutab eelmise päeva tulemust. Seepärast on oluline teha Päev 1 korralikult — vale analüüs → vale andmebaas → vale arhitektuur.

---

## Allikad

Loe lisaks — kõik eesti keeles:

- [Mis on kasutajalugu? — Vikipeedia](https://et.wikipedia.org/wiki/Kasutajalugu) — lühike selgitus näidetega
- [Kasutajalood — TLU Digitaru](https://web.htk.tlu.ee/digitaru/testimine/chapter/tarkvara-arendusnouded/) — õppematerjal harjutustega
- [3-kihiline arhitektuur — BCS Itera](https://www.itera.ee/2015/01/mis-3-kihiline-majandustarkvara-arhitektuur-ja-miks-seda-vaja/) — praktiline selgitus tuttavate näidetega
- [IT arhitektuur — agiil.github.io](https://agiil.github.io/IT/Arhi) — põhjalikum lugemine

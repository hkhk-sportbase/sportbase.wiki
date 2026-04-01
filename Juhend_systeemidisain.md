# Süsteemidisain — miks ja kuidas?

> Sa oled IT spetsialist. Sinu töö ei ole lihtsalt koodi kirjutada — sinu töö on **lahendada inimeste probleeme** tehnoloogiaga. See juhend selgitab kuidas professionaal sellele läheneb.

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

## 2. Kes kasutab meie süsteemi?

HKHK spordibaasi broneerimissüsteemil on **kolm erinevat kasutajat**. Igaühel on erinevad vajadused.

```mermaid
flowchart TD
    S["🏫 SportBase\nbroneerimissüsteem"]

    S --> T["👨‍🏫 Treener\nvaatab oma treeninguid\nnäeb osalejaid\nmärgib kohalolekut"]
    S --> O["🧑‍🎓 Õpilane\nvaatab ajakava\nbroneerib koha\ntühistab broneeringu"]
    S --> A["👩‍💼 Admin\nhaldab spordialasid\nmuudab ajakavasid\nnäeb statistikat"]
```

**Miks see oluline on?**
Treener ei vaja sama ekraani mis õpilane. Admin vajab hoopis teistsugust vaadet. Kui seda ei mõtle läbi enne ehitamist — teed ühe ekraani mis ei sobi kellelegi hästi.

---

## 3. Kasutaja vajadusest → andmebaasini

Vaata kuidas üks lihtne vajadus muutub andmebaasi tabeliks.

> **Näide on lillede poe kohta** — mitte spordibaasi kohta. Spordibaasi pead ise lahendama!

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

## 4. Süsteemi suur pilt

Kui kõik osad kokku panna, näeb HKHK spordibaasi süsteem välja nii:

```mermaid
flowchart LR
    subgraph Kasutaja["💻 Kasutaja seade"]
        B["Brauser\n(Chrome, Firefox...)"]
    end

    subgraph Server["🖥️ Linux Server\n(sinu VM)"]
        W["Veebiserver"]
        A["Rakendus"]
    end

    subgraph DB["🗄️ Andmebaas"]
        M["MySQL\n(sinu tabelid)"]
    end

    B -->|"HTTP päring\nnäita ajakava"| W
    W --> A
    A -->|"SELECT * FROM\ntreeningud"| M
    M -->|"andmed tagasi"| A
    A -->|"HTML leht"| B
```

**Sinu roll selles projektis:**
- Sa ehitad **serveri** (Päev 2 — Linux + MySQL)
- Sa kavandad **andmebaasi** (Päev 1 — ERD + SQL)
- Sa dokumenteerid **kogu süsteemi** (Päev 3–4 — arhitektuur, võrk, SLA)

---

## 5. Kuidas see kõik kokku käib?

```mermaid
flowchart TD
    P1["📅 Päev 1\nUuring + disain"]
    P2["📅 Päev 2\nEhitamine"]
    P3["📅 Päev 3\nSüsteem tervikuna"]
    P4["📅 Päev 4\nDokumentatsioon"]

    P1 --> |"ERD → SQL"| P2
    P2 --> |"server + andmebaas → arhitektuur"| P3
    P3 --> |"kõik kokku → kirjeldus"| P4

    P1 --- A["✏️ Spordibaasi analüüs\nKasutajalood\nWireframe\nERD"]
    P2 --- B["🖥️ Linux server\nMySQL andmebaas\nRiistvara kavand"]
    P3 --- C["🌐 Arhitektuuriskeem\nVõrgudiagramm\nSLA + backup"]
    P4 --- D["📄 Kasutajajuhend\nTehniline kirjeldus\nInglis README"]
```

Iga päev kasutab eelmise päeva tulemust. Seepärast on oluline teha Päev 1 korralikult — vale analüüs → vale andmebaas → vale arhitektuur.

---

## Allikad

Loe lisaks — kõik eesti keeles:

- [Mis on kasutajalugu? — Vikipeedia](https://et.wikipedia.org/wiki/Kasutajalugu) — lühike selgitus näidetega
- [Kasutajalood — TLU Digitaru](https://web.htk.tlu.ee/digitaru/testimine/chapter/tarkvara-arendusnouded/) — õppematerjal harjutustega
- [Klient-server arhitektuur — delachieve.com](https://et.delachieve.com/klient-server-arhitektuur-funktsioonide-koostoimed/) — mis on klient, server, andmebaas
- [3-kihiline arhitektuur — BCS Itera](https://www.itera.ee/2015/01/mis-3-kihiline-majandustarkvara-arhitektuur-ja-miks-seda-vaja/) — praktiline selgitus tuttavate näidetega
- [IT arhitektuur — agiil.github.io](https://agiil.github.io/IT/Arhi) — põhjalikum lugemine

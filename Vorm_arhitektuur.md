# Süsteemiarhitektuuri vorm

Siin kavandad kuidas HKHK broneerimiskeskus tervikuna töötaks. See on "pakkumine tellijale".

---

## Tühi vorm — täida ise

### 1. Süsteemi ülevaade
- Mis süsteem on ja mida teeb: *(2-3 lauset)*
- Kes kasutavad: *(rollid ja ligikaudne arv)*
- Peamine eesmärk: *(1 lause)*

### 2. Komponendid

| Komponent | Mis see on | Mida teeb | Tehnoloogia |
|---|---|---|---|
| | | | |
| | | | |

### 3. Arhitektuuriskeem
*(Joonista tööriistaga — näita kuidas komponendid omavahel suhtlevad. Salvesta `docs/arhitektuur.png`)*

### 4. Andmevoog
Kirjelda kuidas andmed liiguvad — vali üks kasutajalugu ja jälgi samm-sammult:
- Kasutaja teeb midagi → mis juhtub serveris? → mis andmebaasis? → mis kuvatakse?

### 5. Riskid ja nõrkused
- Mis võib katki minna?
- Mis on single point of failure?

---

## Näide — Lillede poe arhitektuur

> [!WARNING]
> See näide on **lillede poe** kohta. Spordibaasi arhitektuur pead ise läbi mõtlema!

### Komponendid

| Komponent | Mida teeb | Tehnoloogia |
|---|---|---|
| Veebiserver | Kuvab poe lehekülgi | Nginx, Linux |
| Andmebaas | Hoiab lilled, kliendid, tellimused | MySQL |
| Varundus | Öine koopia andmebaasist | cron + mysqldump |

### Andmevoog — klient tellib lilli

```
Klient valib lilli brauseris
    → veebiserver küsib andmebaasist saadaval lilled
    → klient kinnitab tellimuse
    → veebiserver salvestab tellimuse andmebaasi
    → klient saab kinnituse
```

### Riskid
- Kui andmebaas kukub → kogu pood maas → lahendus: igaöine backup

---

## Allikad

- [Juhend_systeemidisain](Juhend_systeemidisain) — süsteemi "suure pildi" selgitus
- [diagrams.net](https://app.diagrams.net/) — skeemide joonistamine
- [Lucidchart](https://www.lucidchart.com/) — teine võimalus
- [Miro](https://miro.com/) — vabam tahvel
- AI prompt: "Mis komponendid on vaja veebipõhisel broneerimissüsteemil? Selgita lihtsalt."

## Kontrolli ennast

- Kas sinu komponendid vastavad sinu ERD-le ja riistvara kavandile?
- Kas andmevoog kirjeldab kuidas sinu kasutajalood tegelikult töötavad?
- Kas arhitektuuriskeem ja võrgudiagramm on omavahel kooskõlas?

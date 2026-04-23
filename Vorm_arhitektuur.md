# Süsteemiarhitektuuri vorm

Siin kavandad kuidas HKHK broneerimiskeskus tervikuna töötaks. See on "pakkumine tellijale".

---

## Minimaalne nõue: viis komponenti

Iga töötav süsteem vajab vähemalt viit asja. Sinu arhitektuuridiagrammis peab igaüks olema näha:

1. **Kasutaja/klient** — kes ja millega süsteemile ligi pääseb (nt brauser)
2. **Veebiserver / rakendus** — mis kasutaja päringud vastu võtab
3. **Andmebaas** — kus andmed tegelikult elavad
4. **Tulemüür** — mis lubab ja mis keelab
5. **Backup** — kuidas süsteem halva päeva üle elab

Vt [Juhend_systeemidisain](Juhend_systeemidisain) — seal on täielik näidisdiagramm.

---

## Tühi vorm — täida ise

### 1. Süsteemi ülevaade
- Mis süsteem on ja mida teeb: *(2-3 lauset)*
- Kes kasutavad: *(rollid ja ligikaudne arv)*
- Peamine eesmärk: *(1 lause)*

### 2. Komponendid (vähemalt viis)

| Komponent | Mis see on | Mida teeb | Tehnoloogia |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

### 3. Arhitektuuriskeem
*(Joonista tööriistaga — näita kuidas komponendid omavahel suhtlevad. Iga nool peab olema märgistatud — mida see suhtlus teeb. Salvesta `docs/arhitektuur.png`)*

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

### Komponendid (viis + backup)

| Komponent | Mida teeb | Tehnoloogia |
|---|---|---|
| Klient (brauser) | Ostleb, tellib lilli | Chrome, Firefox |
| Veebiserver | Kuvab poe lehekülgi | Nginx, Linux |
| Andmebaas | Hoiab lilled, kliendid, tellimused | MySQL |
| Tulemüür | Lubab ainult 443 (HTTPS), 22 (SSH) | UFW |
| Backup | Öine koopia andmebaasist | cron + mysqldump |

### Andmevoog — klient tellib lilli

```
Klient valib lilli brauseris
    → HTTPS → tulemüür lubab läbi
    → veebiserver küsib andmebaasist saadaval lilled
    → klient kinnitab tellimuse
    → veebiserver salvestab tellimuse andmebaasi
    → klient saab kinnituse
```

### Riskid
- Kui andmebaas kukub → kogu pood maas → lahendus: igaöine backup
- Kui tulemüür on kinni pandud valesti → keegi ei saa ligi → lahendus: alati testi enne

---

## Allikad

- [Juhend_systeemidisain](Juhend_systeemidisain) — süsteemi "suure pildi" selgitus, viis komponenti
- [diagrams.net](https://app.diagrams.net/) — skeemide joonistamine
- [Mermaid](https://mermaid.live/) — renderib GitHubis
- AI prompt: "Mis komponendid on vaja veebipõhisel broneerimissüsteemil? Selgita lihtsalt."

## Kontrolli ennast

- Kas sinu diagrammil on **vähemalt viis komponenti**?
- Kas iga nool näitab, mida see suhtlus teeb (HTTPS, SQL, varundus)?
- Kas sinu komponendid vastavad sinu ERD-le ja riistvara kavandile?
- Kas andmevoog kirjeldab kuidas sinu kasutajalood tegelikult töötavad?

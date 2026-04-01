# Serveri koormuse juhend

> Selles juhendis õpid: mis on serveri koormus, kuidas arvutada mitu kasutajat server vastu peab, ja millised specs valida.

---

## Kuidas arvutada — 4 sammu

> Tee need sammud järjest. Iga sammu vastus läheb järgmise sisendiks.

**Samm 1 — Mitu kasutajat sul on?**
```
Loe kokku: treenerid + õpilased + adminid = KOKKU registreeritud
```

**Samm 2 — Mitu neist on korraga sees tipptunnil?**
```
KOKKU × 20% = samaaegseid kasutajaid tipptunnil
(väike sisesüsteem nagu kool → kasuta 20%)
```

**Samm 3 — Mitu serveripäringut see teeb?**
```
samaaegseid kasutajaid ÷ 10 = päringuid sekundis
(iga kasutaja teeb keskmiselt 1 päringu iga 10 sekundi tagant)
```

**Samm 4 — Mis server vajad?**
```
< 10 päringut/s  →  1 CPU, 1 GB RAM  (odav VPS, ~5€/kuu)
10–50 päringut/s →  2 CPU, 2 GB RAM
50+ päringut/s   →  2+ CPU, 4+ GB RAM
```

**Näide arvutusega:**
```
400 õpilast + 6 treenerit + 2 admini = 408 kasutajat
408 × 20% = ~82 samaaegselt tipptunnil
82 ÷ 10 = ~8 päringut sekundis
→ piisab: 1 CPU, 1 GB RAM
```

---

## Mis probleem on?

Sa ostad liiga nõrga serveri → leht on aeglane → kasutajad lahkuvad.
Sa ostad liiga võimsa serveri → maksad 10× rohkem kui vaja.

Lahendus: **arvuta enne, osta pärast.**

---

## Põhimõisted

| Termin | Eesti keeles | Mis see tähendab |
|---|---|---|
| Concurrent users | Samaaegsed kasutajad | Mitu inimest kasutab süsteemi SAMAL AJAL |
| Request | Päring | Üks tegevus mida brauser serverile saadab (lehe laadimine, nupu vajutamine) |
| Peak hour | Tipptund | Kellaaeg millal kasutajaid on kõige rohkem |
| Response time | Vastusaeg | Kui kaua kulub serveri vastamiseks (eesmärk: <1 sekund) |
| Throughput | Läbilaskevõime | Mitu päringut server suudab sekundis töödelda |
| CPU load | Protsessori koormus | Mitu % protsessorist on kasutuses (>80% = probleem) |

---

## Kuidas arvutada samaagseid kasutajaid?

Kõik registreeritud kasutajad EI kasuta süsteemi korraga. Tegelikkuses:

```
Registreeritud kasutajaid: 400
                    ↓
Aktiivsed päeval:   ~30%  →  120 kasutajat
                    ↓
Tipptunnil samal ajal: ~20%  →  24 kasutajat
```

**Rusikareegel:**
- Väike sisevõrgu süsteem (kool, kontor): **10–20%** korraga
- Avalik veebileht tavapäeval: **1–5%** korraga
- Tipptunnil (müük, eksam, registreerimine): kuni **50%** korraga

```mermaid
flowchart LR
    A["400 kasutajat\nregistreeritud"] --> B["120 aktiivsed\npäeva jooksul\n(30%)"]
    B --> C["24 samaaegselt\ntipptunnil\n(20% aktiivsetest)"]
    C --> D["~5 päringut/s\n(iga kasutaja teeb\n1 päringu/5 sek)"]
```

---

## Näide — Lillede poe koormuse arvutus

> Lillede pood: 200 klienti, 3 florist, 1 admin. Tipptund: sõbrapäev hommik.

**1. samm — mitu kasutajat korraga?**

```
200 klienti × 40% tipptunnil = 80 klienti korraga
+ 3 florist + 1 admin = 84 kasutajat samaaegselt
```

**2. samm — mitu päringut sekundis?**

Iga kasutaja teeb umbes 1 päringu iga 10 sekundi tagant (vaatab kataloogi, klõpsab).

```
84 kasutajat ÷ 10 sekundit = ~8 päringut sekundis tipptunnil
```

**3. samm — mis server seda vastu peab?**

| Päringuid/s | Mis server |
|---|---|
| < 10 | Odav VPS (1 CPU, 1 GB RAM) — 4–6 €/kuu |
| 10–100 | Keskmine server (2 CPU, 4 GB RAM) — 15–30 €/kuu |
| 100–1000 | Tugev server (4+ CPU, 8+ GB RAM) — 50+ €/kuu |
| 1000+ | Mitu serverit + load balancer |

*Lillede poe jaoks piisab odavast VPS-ist.*

---

## Mida MySQL vajab?

MySQL andmebaas vajab RAM-i **puhvrite** jaoks — sageli loetavad andmed hoitakse mälus, mitte ei loeta kettalt iga kord.

```mermaid
flowchart LR
    P["Päring tuleb"] --> C{"Andmed\nRAM-is?"}
    C -->|"Jah ✅"| R["Vastus kiire\n~1ms"]
    C -->|"Ei ❌"| D["Loe kettalt\n~10ms"] --> R
```

**Rusikareegel MySQL RAM-i jaoks:**
- Väike andmebaas (<100 MB): 512 MB RAM piisab
- Keskmine (<1 GB): 2 GB RAM
- Suur (>1 GB): andmemaht × 2 RAM-i

Spordibaas on väike — kogu andmemaht alla 50 MB. 1 GB RAM on rohkem kui piisav.

---

## Kettaruum — mida arvestada?

```
OS (Ubuntu Server):     ~5 GB
MySQL andmebaas:        andmemaht × 3 (kasv + logid + tmp)
Backupid:               andmemaht × päevade_arv
Tuleviku kasv:          +50% varu
─────────────────────────────
Kokku minimaalselt:     ~20 GB sobib enamikule kooliprojektidele
```

---

## Kuidas kontrollida päriselt?

Kui server on juba püsti, saad vaadata koormust:

```bash
top              # protsessor ja RAM reaalajas
htop             # ilusam versioon (install: sudo apt install htop)
df -h            # kettaruum
free -h          # RAM kasutus
```

MySQL koormus:
```sql
SHOW STATUS LIKE 'Threads_connected';   -- samaaegsed ühendused
SHOW STATUS LIKE 'Queries';             -- päringute koguarv
```

---

## Kokkuvõte — kuidas mõelda

```mermaid
flowchart TD
    A["Mitu kasutajat\nregistreeritud?"] --> B["× tipptunni %\n= samaaegsed kasutajad"]
    B --> C["÷ 10 sek\n= päringuid sekundis"]
    C --> D{"Päringuid/s?"}
    D -->|"< 10"| E["Odav VPS\n1 CPU, 1 GB RAM\n4-6€/kuu"]
    D -->|"10-100"| F["Keskmine\n2 CPU, 4 GB RAM\n15-30€/kuu"]
    D -->|"> 100"| G["Tugev server\nvõi mitu serverit"]
```

---

## Allikad

**Eesti keeles:**
- [Sõnastik](https://github.com/hkhk-sportbase/sportbase/wiki/Sonastik) — kõik terminid eesti keeles
- AI prompt: "Selgita lihtsalt mis on serveri koormus ja mitu kasutajat suudab Ubuntu server 1 CPU ja 1 GB RAM-iga korraga teenindada"

**Inglise keeles (põhjalikumad):**
- [DigitalOcean — How to choose a server size](https://www.digitalocean.com/community/tutorials/how-to-choose-a-droplet-plan) — praktilised näited
- [MySQL Performance Tuning Primer](https://github.com/BMDan/tuning-primer.sh) — automaatne analüüs
- [Little's Law (Wikipedia)](https://en.wikipedia.org/wiki/Little%27s_law) — matemaatiline taust (samaaegne kasutaja = saabumiskiirus × vastusaeg)
- [Hetzner Cloud kalkulaator](https://www.hetzner.com/cloud) — reaalsed hinnad ja specs

**Arvuta ise:**
- [Hetzner Cloud](https://www.hetzner.com/cloud) — VPS hinnad alates 4€/kuu
- `top` / `htop` — serveri tegelik koormus reaalajas

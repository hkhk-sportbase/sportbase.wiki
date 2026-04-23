# Võrgukonfiguratsiooni vorm

> [!NOTE]
> Loe esmalt: [Sõnastik](https://github.com/hkhk-sportbase/sportbase/wiki/Sonastik) — IP, subnet, DHCP, DNS, tulemüür

Sa dokumenteerid oma serveri võrgukonfiguratsiooni + kavandad kuidas broneerimiskeskuse võrk üldiselt töötaks.

---

## Näide — Lillede poe võrgukonfiguratsioon

> [!WARNING]
> Lillede poe näide — et näidata KUIDAS mõelda. Spordibaasi võrk kavandad ise!

Lillede poel on 1 server, 3 töötajate arvutit, 1 kassaterminal. Kliendid ei pääse sisevõrku — nad kasutavad avalikku veebilehte.

**Florist küsis endalt:**
- Mitu seadet on meil? → 5 seadet + server = vajame /24 subneti
- Mis peab avalikust netist kättesaadav olema? → ainult veebileht (port 443)
- Mis ei tohi väljastpoolt ligipääsetav olla? → andmebaas (port 3306)

```
[Internet]
     |
[Tulemüür/Ruuter]  10.0.0.1
     |
[Veebiserver]  10.0.0.10  ← ainult see on välisvõrgust nähtav
[Andmebaas]    10.0.0.10  ← samal serveril, ainult sisevõrgust
     |
[Töötajate arvutid] 10.0.0.100-102  ← DHCP
[Kassaterminal]     10.0.0.103      ← DHCP
```

### IP-aadresside plaan

| Seade/teenus | IP aadress | Märkused |
|---|---|---|
| Ruuter (gateway) | 10.0.0.1 | Ühtlasi tulemüür |
| Server (veeb + DB) | 10.0.0.10 | Staatiline — ei muutu |
| Töötajad + kassa | 10.0.0.100–110 | DHCP — muutuvad, aga see on OK |

*Miks 10.x.x.x? RFC 1918 — see on privaatmõrk, ei lähe internetti.*

### Tulemüüri reeglid

| Port | Protokoll | Lubatud/keelatud | Miks |
|---|---|---|---|
| 443 | TCP | Lubatud (sisse) | HTTPS veebileht — kliendid peavad pääsema |
| 22 | TCP | Lubatud (ainult admin IP) | SSH halduseks, mitte kõigile |
| 3306 | TCP | Keelatud väljastpoolt | MySQL on ainult sisevõrgus |

*Florist mõtles: mis porte kasutavad minu teenused? Mis peab avalikult kättesaadav olema?*

---

## Sinu ülesanne — täida ise

### 1. Sinu serveri võrgukonfiguratsioon

| Parameeter | Väärtus |
|---|---|
| IP aadress | |
| Gateway | |
| Võrgumask | |
| DNS server | |
| Kasutatud konfiguratsioonifail | *(nt /etc/netplan/...yaml, /etc/network/interfaces)* |

### 2. Avatud pordid sinu serveris

Käsu `ss -plunt` väljund → vali sealt pordid ja dokumenteeri:

| Port | Teenus | Avatud või suletud | Miks |
|---|---|---|---|
| 22 | SSH | | |
| 443 | HTTPS | | |
| 3306 | MySQL | | |
| 80 | HTTP | | |

### 3. Võrgutopoloogia
*(Joonista diagrams.net-is või Mermaidiga. Salvesta `docs/vorgudiagramm.png`)*

### 4. Põhjendus
- Miks sa kasutad SELLIST IP-aadressi?
- Mis vahe on staatilisel ja dünaamilisel IP-l?
- Miks server vajab staatilist IP-d?

---

## Mõtle

- Mis pordid sinu süsteem päriselt kasutab? (HTTPS=443, MySQL=3306, SSH=22)
- Mis EI TOHI väljastpoolt kättesaadav olla?
- Mis juhtub kui sa oma serveri IP-aadressi iga nädal vahetad?

## Allikad

- [diagrams.net — Network Diagram templates](https://app.diagrams.net/) — vali "Network" template
- [Subnet Calculator](https://www.subnet-calculator.com/) — alamvõrkude arvutamiseks
- AI prompt: "Selgita mis vahe on staatilisel ja dünaamilise IP aadressil ja millal kumba kasutada"
- AI prompt: "Mis on tulemüüri reegel ja miks port 3306 peaks olema suletud väljastpoolt?"

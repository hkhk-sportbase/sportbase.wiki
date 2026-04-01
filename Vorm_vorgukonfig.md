# Võrgukonfiguratsiooni vorm

> [!NOTE]
> Loe esmalt: [Sõnastik](https://github.com/hkhk-sportbase/sportbase/wiki/Sonastik) — IP, subnet, DHCP, DNS, tulemüür

Sa kavandad dokumendina kuidas broneerimiskeskuse võrk töötaks. Sa ei seadista seda päriselt — see on plaan.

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
[DB server]    10.0.0.20  ← ainult sisevõrgust
     |
[Töötajate arvutid] 10.0.0.100-102  ← DHCP
[Kassaterminal]     10.0.0.103      ← DHCP
```

### IP-aadresside plaan

| Seade/teenus | IP aadress | Märkused |
|---|---|---|
| Ruuter (gateway) | 10.0.0.1 | Ühtlasi tulemüür |
| Veebiserver | 10.0.0.10 | Staatiline — ei muutu |
| Andmebaasiserver | 10.0.0.20 | Staatiline — ainult sisevõrk |
| Töötajad + kassa | 10.0.0.100–110 | DHCP — muutuvad, aga see on OK |

*Miks 10.x.x.x? RFC 1918 — see on privaatmõrk, ei lähe internetti.*

### Tulemüüri reeglid

| Port | Protokoll | Lubatud/keelatud | Miks |
|---|---|---|---|
| 443 | TCP | Lubatud (sisse) | HTTPS veebileht — kliendid peavad pääsema |
| 80 | TCP | Lubatud → redirect 443 | HTTP suunatakse HTTPS-i |
| 22 | TCP | Lubatud (ainult admin IP) | SSH halduseks, mitte kõigile |
| 3306 | TCP | Keelatud väljastpoolt | MySQL on ainult sisevõrgus |

*Florist mõtles: mis porte kasutavad minu teenused? Mis peab avalikult kättesaadav olema?*

---

## Sinu ülesanne — täida ise

### 1. Võrgutopoloogia
*(Joonista diagrams.net-is. Salvesta `docs/vorgudiagramm.png`)*

### 2. IP-aadresside plaan

| Seade/teenus | IP aadress | Subnet mask | Märkused |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### 3. Alamvõrgud (subnets)

| Alamvõrk | Aadressivahemik | Otstarve | Seadmete arv |
|---|---|---|---|
| | | | |

### 4. DHCP konfiguratsioon

| Parameeter | Väärtus |
|---|---|
| DHCP server | |
| IP vahemik | |
| Lease time | |
| Default gateway | |
| DNS server | |

### 5. DNS konfiguratsioon

| Nimi | Tüüp | Väärtus | Otstarve |
|---|---|---|---|
| | | | |

### 6. Tulemüüri reeglid

| # | Port | Protokoll | Lubatud/keelatud | Põhjus |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

### 7. Põhjendus
Miks sa valisid just selle IP-aadressivahemiku? Mis alternatiive kaalusid?

---

## Mõtle

- Mitu serverit sul on? Kas iga server vajab staatilist IP-d? Miks?
- Mis pordid sinu süsteem kasutab? (HTTP=80, HTTPS=443, MySQL=3306, SSH=22)
- Mis ei tohi väljastpoolt kättesaadav olla?
- Kas HA lahenduses on VIP samuti IP-plaanis märgitud?

## Allikad

- [diagrams.net — Network Diagram templates](https://app.diagrams.net/) — vali "Network" template
- [Subnet Calculator](https://www.subnet-calculator.com/) — alamvõrkude arvutamiseks
- [Juhend_HA](https://github.com/hkhk-sportbase/sportbase/wiki/Juhend_HA) — VIP ja keepalived võrgus
- AI prompt: "Selgita mis vahe on staatilisel ja dünaamilise IP aadressil ja millal kumba kasutada"
- AI prompt: "Mis on tulemüüri reegel ja miks port 3306 peaks olema suletud väljastpoolt?"

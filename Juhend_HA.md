# Kõrge kättesaadavus (High Availability)

> Selles projektis sa **kavandad** HA lahenduse oma süsteemidisainis ja kirjutad konfiguratsiooni — päriselt ei ehita. Nii tehakse päris IT projektides: kavand enne, ehitamine hiljem.

---

## Mis probleem on?

Sul on üks server. Mis juhtub kui see kukub?

```mermaid
flowchart LR
    K["👤 Kasutaja"] --> S["🖥️ Server"]
    S -->|"server kukub 💥"| X["❌ Süsteem maas\nkõik näevad viga"]
```

See on **single point of failure** — üks punkt mis võib kogu süsteemi maha võtta.

---

## Lahendus: kaks serverit + automaatne ülevõtmine

```mermaid
flowchart LR
    K["👤 Kasutaja"] --> VIP["🌐 VIP\n192.168.x.100"]
    VIP --> M["🖥️ Master\n(aktiivne)"]
    VIP -.->|"master kukub → slave võtab üle"| S["🖥️ Slave\n(ootab)"]
    M <-->|"keepalived jälgib"| S
```

**Master** — põhiserver, kus töö käib.

**Slave** — varuserver. Kui master kukub, võtab üle automaatselt sekunditega.

**VIP (Virtual IP)** — üks IP-aadress mida jagavad mõlemad serverid. Kasutaja ühendub alati VIP-ile — ei pea teadma kumb server töötab.

**Keepalived** — tarkvara mis jälgib serverite tervist ja annab VIP slave-ile kui master ei vasta.

---

## Kuidas see töötab?

```mermaid
sequenceDiagram
    participant K as Kasutaja
    participant VIP as VIP
    participant M as Master
    participant S as Slave
    participant KA as Keepalived

    K->>VIP: päring
    VIP->>M: läheb masterile
    M->>K: vastus OK ✅

    Note over M,KA: Master kukub 💥
    KA->>KA: master ei vasta 3s
    KA->>S: võta VIP üle!
    K->>VIP: uus päring
    VIP->>S: läheb nüüd slave-ile
    S->>K: vastus OK ✅
    Note over K: kasutaja ei märganud midagi
```

---

## Näide — Lillede poe HA

> [!WARNING]
> Näide on lillede poe kohta. Spordibaasi kavandad ise!

Lillede poel on 2 serverit:

| | Master | Slave |
|---|---|---|
| IP | 192.168.1.10 | 192.168.1.11 |
| VIP | 192.168.1.100 | 192.168.1.100 |
| Keepalived state | MASTER | BACKUP |
| Priority | 101 | 100 |

Hoolduse stsenaarium:
```
1. Admin võtab masteri maha: systemctl stop keepalived
2. Keepalived annab VIP slave-ile (priority väiksem → slave võtab üle)
3. Kasutajad ei märka — VIP on sama
4. Admin teeb hoolduse masteril
5. Master tagasi: systemctl start keepalived → master võtab VIP tagasi
```

---

## Mida teed

### 1. Kavandad arhitektuuriskeemil

- 2 serverit (master + slave) oma IP-dega
- VIP eraldi märgitud
- Keepalived — komponent mõlemas serveris
- MySQL replikatsioon — märgitud andmevoos

### 2. Kirjutad keepalived konfiguratsiooni

Loe allikatest mis parameetrid on vaja, siis kirjuta ise `keepalived.conf` mõlemale serverile.

Küsimused mida mõelda:
- `vrrp_instance` — mis see on?
- `state MASTER` vs `state BACKUP` — mis vahe?
- `priority` — miks masteril kõrgem number?
- `virtual_ipaddress` — kuhu VIP kirjutatakse?

Kirjuta `paev3/task1_arhitektuur_vork.md` juurde:
- Mõlema serveri konfig failid
- Selgitus: mis juhtub kui master kukub?
- Selgitus: kuidas teed hooldust ilma kasutajad märkaksid?

---

## ⭐ Tahad raskemat?

### Load balancer

Load balancer ei vaheta ainult rikke korral — ta **jaotab koormuse** mitme serveri vahel kogu aeg:

```mermaid
flowchart LR
    K1["👤"] --> LB["⚖️ Load Balancer\nHAProxy / Nginx"]
    K2["👤"] --> LB
    K3["👤"] --> LB
    LB --> S1["🖥️ Server 1"]
    LB --> S2["🖥️ Server 2"]
    LB --> S3["🖥️ Server 3"]
```

Üks server hoolduses → load balancer suunab teistele. Kasutajad ei märka.

### Reverse proxy

Seisab kasutajate ja serverite vahel — peidab tegelikud serverid, haldab SSL:

```mermaid
flowchart LR
    K["👤 Kasutaja"] --> RP["🔀 Reverse Proxy\nNginx"]
    RP --> WEB["🖥️ Veebiserver"]
    RP --> DB["🗄️ Andmebaas"]
```

---

## Allikad

**Taust:**
- [High Availability — Wikipedia](https://en.wikipedia.org/wiki/High_availability)
- [VRRP — Wikipedia](https://en.wikipedia.org/wiki/Virtual_Router_Redundancy_Protocol) — protokoll mida keepalived kasutab

**Keepalived:**
- [Keepalived ametlik dok](https://keepalived.readthedocs.io/) — `keepalived.conf` parameetrid
- [Keepalived konfig näited](https://github.com/acassen/keepalived/tree/master/doc/samples) — ametlikud näited
- [DigitalOcean — Keepalived + HAProxy](https://www.digitalocean.com/community/tutorials/how-to-set-up-highly-available-haproxy-keepalived-ubuntu) — hea selgitus

**MySQL replikatsioon:**
- [MySQL Replication — ametlik dok](https://dev.mysql.com/doc/refman/8.0/en/replication.html)
- [DigitalOcean — MySQL Master-Slave Replication](https://www.digitalocean.com/community/tutorials/how-to-set-up-master-slave-replication-in-mysql)

**Load balancer / Reverse proxy:**
- [HAProxy docs](https://www.haproxy.org/#docs)
- [Nginx load balancing](https://nginx.org/en/docs/http/load_balancing.html)
- [DigitalOcean — HAProxy intro](https://www.digitalocean.com/community/tutorials/an-introduction-to-haproxy-and-load-balancing-concepts)

**Otsi:**
- "keepalived.conf example master backup"
- "load balancer vs reverse proxy"
- "mysql master slave replication ubuntu"

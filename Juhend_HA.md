# Kõrge kättesaadavus (High Availability)

> Selles projektis sa **ei ehita** HA lahendust päriselt — aga **kavandad selle oma süsteemidisainis**. Päris IT projektis koostatakse HA kavand enne ehitamist. See ongi sinu ülesanne.

---

## Mis probleem on?

Sul on üks server. Mis juhtub kui see kukub?

```mermaid
flowchart LR
    K["👤 Kasutaja"] --> S["🖥️ Server"]
    S -->|"server kukub 💥"| X["❌ Süsteem maas\nkõik näevad viga"]
```

Kõik kasutajad saavad vea. Keegi ei saa broneerida. Treener ei näe osalejaid. See on **single point of failure** — üks punkt mis võib kogu süsteemi maha võtta.

---

## Lahendus: kaks serverit + automaatne ülevõtmine

```mermaid
flowchart LR
    K["👤 Kasutaja"] --> VIP["🌐 VIP\n192.168.x.100\n(virtuaalne IP)"]
    VIP --> M["🖥️ Master server\n(aktiivne)"]
    VIP -.->|"kui master kukub"| S["🖥️ Slave server\n(ootab)"]
    M <-->|"keepalived\njälgib"| S
```

**Kolm uut mõistet:**

**Master server** — põhiserver, kus töö käib. Kasutajad ühenduvad siia.

**Slave server** — varuserver, ootab. Kui master kukub, võtab slave üle — automaatselt, sekunditega.

**VIP (Virtual IP)** — üks IP-aadress mida jagavad mõlemad serverid. Kasutaja ühendub alati VIP-ile — ei pea teadma kumb server parasjagu töötab.

**Keepalived** — tarkvara mis jälgib serverite tervist. Kui master ei vasta → annab VIP slave-ile → slave hakkab tööle.

---

## Kuidas see päriselt töötab?

```mermaid
sequenceDiagram
    participant K as Kasutaja
    participant VIP as VIP 192.168.x.100
    participant M as Master
    participant S as Slave
    participant KA as Keepalived

    K->>VIP: ühendan broneerimissüsteemi
    VIP->>M: päring läheb masterile
    M->>K: vastus OK ✅

    Note over M,KA: Master kukub 💥
    KA->>KA: master ei vasta 3 sekundit
    KA->>S: anna VIP slave-ile!
    S->>VIP: võtan VIP üle

    K->>VIP: teen uue päringu
    VIP->>S: päring läheb nüüd slave-ile
    S->>K: vastus OK ✅
    Note over K: kasutaja ei märganud midagi
```

Kasutaja **ei märka** et server vahetus. VIP-aadress jääb samaks.

---

## Mida sa kavandad (süsteemidisainis)

Sinu **arhitektuuriskeemil** ja **võrgudiagrammil** peavad olema:

- [ ] **2 serverit** — master ja slave, mõlemal oma IP
- [ ] **VIP** — virtuaalne IP mille kaudu kasutajad ühenduvad
- [ ] **Keepalived** — märgitud kui komponent mis jälgib serverite tervist
- [ ] **MySQL replikatsioon** — märgitud andmevoos
- [ ] **Selgitus** — kirjuta miks see lahendus valitud on ja mis juhtub kui master kukub

---

## Allikad

**Mis on HA ja VRRP:**
- [High Availability — Wikipedia](https://en.wikipedia.org/wiki/High_availability)
- [VRRP — Wikipedia](https://en.wikipedia.org/wiki/Virtual_Router_Redundancy_Protocol) — protokoll mida keepalived kasutab

**Keepalived konfiguratsioon:**
- [Keepalived ametlik dokumentatsioon](https://keepalived.readthedocs.io/) — `keepalived.conf` parameetrid
- [Keepalived konfig näited — GitHub](https://github.com/acassen/keepalived/tree/master/doc/samples) — ametlikud näited
- [DigitalOcean — Keepalived with HAProxy](https://www.digitalocean.com/community/tutorials/how-to-set-up-highly-available-haproxy-keepalived-ubuntu) — põhimõte sama, hea selgitus

**MySQL replikatsioon:**
- [MySQL Replication — ametlik dok](https://dev.mysql.com/doc/refman/8.0/en/replication.html)
- [DigitalOcean — MySQL Master-Slave Replication](https://www.digitalocean.com/community/tutorials/how-to-set-up-master-slave-replication-in-mysql)

**Otsi veel:**
- "keepalived.conf example master backup"
- "VRRP virtual ip ubuntu"
- "mysql replication how it works"

---

## Mida teed

### 1. Kavandad süsteemidisainis

Sinu arhitektuuriskeemil ja võrgudiagrammil peavad olema:

- 2 serverit (master + slave) oma IP-dega
- VIP — virtuaalne IP mille kaudu kasutajad ühenduvad
- Keepalived — märgitud kui komponent
- MySQL replikatsioon — märgitud andmevoos

### 2. Kirjutad konfiguratsiooni

Kirjuta keepalived konfig failid — nii nagu päris serveris oleksid. Kasuta allpool olevaid allikaid et saada aru mis parameetrid on vaja.

`keepalived.conf` master serverile — mida see fail sisaldab?
- `vrrp_instance` — mis see on?
- `state MASTER` vs `state BACKUP`
- `virtual_ipaddress` — kuhu VIP kirjutatakse?
- `priority` — miks masteril kõrgem number?

Kirjuta `paev3/task1_arhitektuur_vork.md` juurde:
- Mõlema serveri konfig failid
- Selgitus: mis juhtub kui master kukub?
- Selgitus: kuidas saad hoolduseks masteri maha võtta ilma et kasutajad märkaksid?

---

## Miks see on päris IT töö?

Iga ettevõtte tootmissüsteem töötab sellel põhimõttel. Pangad, haiglad, lennufirmad — kõik kasutavad HA-d. Kui sa oskad keepalived-i seadistada, saad rääkida tööintervjuul:

> "Olen seadistanud high availability lahenduse keepalived-iga, kus slave server võtab automaatselt üle kui master kukub."

See on rohkem väärt kui "tean mis on SLA 99.9%".

---

## ⭐ Tahad midagi raskemat proovida?

Kui keepalived on seadistatud ja töötab — siin on järgmised sammud:

### Load balancer

Load balancer jagab kasutajate päringud mitme serveri vahel — mitte ainult ei vaheta servereid rikke korral, vaid **jaotab koormuse**:

```mermaid
flowchart LR
    K1["👤 Kasutaja 1"] --> LB["⚖️ Load Balancer\nHAProxy / Nginx"]
    K2["👤 Kasutaja 2"] --> LB
    K3["👤 Kasutaja 3"] --> LB
    LB --> S1["🖥️ Server 1"]
    LB --> S2["🖥️ Server 2"]
    LB --> S3["🖥️ Server 3"]
```

Kui üks server läheb hooldusesse — load balancer suunab kõik teistele. Kasutajad ei märka.

**Otsi:** "HAProxy ubuntu tutorial", "Nginx load balancer ubuntu"

---

### Reverse proxy

Reverse proxy on server mis seisab kasutajate ja sinu serverite vahel — peidab tegelikud serverid, haldab SSL, jagab päringuid:

```mermaid
flowchart LR
    K["👤 Kasutaja\nhttps://sportbase.hkhk.ee"] --> RP["🔀 Reverse Proxy\nNginx"]
    RP --> WEB["🖥️ Veebiserver"]
    RP --> DB["🗄️ Andmebaas"]
```

**Otsi:** "Nginx reverse proxy tutorial", "what is reverse proxy explained"

---

### Kust lugeda

- [HAProxy docs](https://www.haproxy.org/#docs) — load balancer
- [Nginx as load balancer](https://nginx.org/en/docs/http/load_balancing.html) — ametlik dok
- [DigitalOcean — HAProxy load balancing](https://www.digitalocean.com/community/tutorials/an-introduction-to-haproxy-and-load-balancing-concepts)
- "load balancer vs reverse proxy" — otsi, hea teema mõistmiseks

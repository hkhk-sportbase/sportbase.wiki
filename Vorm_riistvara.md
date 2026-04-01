# Riistvara kavandi vorm

> [!NOTE]
> Loe esmalt: [Juhend_HA](Juhend_HA) — kui palju servereid vaja on ja miks

Kaks osa: (A) dokumenteeri oma praeguse VM specs, (B) kavanda mis riistvara päris broneerimiskeskus vajaks.

---

## A. Oma VM specs — tühi vorm

| Parameeter | Väärtus |
|---|---|
| Masina tüüp (VM / konteiner / füüsiline) | |
| Hypervisor (VirtualBox / Proxmox / muu) | |
| OS | |
| CPU (tuumade arv) | |
| RAM | |
| Kettaruum (kokku / vaba) | |
| Võrguliidesed (mitu? mis tüüpi?) | |
| IP aadressid | |

**Käsud andmete leidmiseks:**
```
uname -a        # OS
lscpu           # CPU tuumad, sagedus
free -h         # RAM
df -h           # kettaruum
ip addr         # võrguliidesed ja IP-d
```

---

## B. Päris süsteemi riistvara kavand — tühi vorm

### Serverid

| Server | Otstarve | CPU | RAM | Ketas | Hind |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

### Võrguseadmed

| Seade | Otstarve | Specs | Hind |
|---|---|---|---|
| | | | |

### Kogu maksumus

| Komponent | Hind |
|---|---|
| | |
| **Kokku** | |

### Oma server vs pilv

| | Oma server | Pilvetenus (VPS) |
|---|---|---|
| Algkulu | | |
| Kuukulu | | |
| Haldustöö | | |
| Plussid | | |
| Miinused | | |

---

## Mida mõelda — vihjed

### Kui palju servereid?

Sul on HA lahendus (2 serverit — master + slave). Mõtle:
- Master server — mis specs vaja?
- Slave server — kas sama specs kui master?
- Proxmox host — mis riistvara peab Proxmox ise olema?

### Kui palju CPU / RAM / ketast?

Mõtle oma koormuse peale:
- Mitu kasutajat korraga? (vt Vorm_koormused)
- MySQL andmebaas — kui palju RAM-i vajab?
- Kas Proxmox jooksutab mitu VM-i korraga?
- Kettaruum: andmebaas + backup + OS + kasvuruumi

### Võrguliidesed — mitu?

HA lahenduses on serveritel tavaliselt **mitu liidest:**
- Üks kasutajaliikluse jaoks (VIP)
- Üks keepalived heartbeat jaoks (serverid räägivad omavahel)
- Proxmox haldusliides

### IP aadressid — kuidas valida?

Privaatmõrgud mida tohib kasutada (RFC 1918):
- `192.168.x.x` — kodus ja väikestes võrkudes
- `10.x.x.x` — suuremad võrgud
- `172.16.x.x` kuni `172.31.x.x` — harvem

Meie labori võrk: küsi koordinaatorilt mis vahemikku kasutame.

### Proxmox?

HKHK laboris on Proxmox — see on hypervisor mis jooksutab VM-e ja konteinereid. Sinu VM elab Proxmox'i peal.

Mõtle: kui palju ressursse Proxmox eraldab sinu VM-ile vs teistele VM-idele?

---

## Allikad — otsi hinnad ise

- [hind.ee](https://hind.ee/) — Eesti hinnavõrdlus
- [Hetzner Cloud](https://www.hetzner.com/cloud) — VPS hinnad
- [Dell PowerEdge serverid](https://www.dell.com/et-ee/) — füüsiliste serverite hinnad
- [Proxmox — mis see on](https://www.proxmox.com/en/proxmox-virtual-environment/overview) — ametlik leht
- AI prompt: "Mis riistvara on vaja HA MySQL serverile mis teenindab 400 kasutajat? Mis CPU, RAM, ketas?"

## Kontrolli ennast

- Kas otsisid hinnad päriselt internetist? (lisa allikad)
- Kas serverite specs vastab koormuse arvutustele?
- Kas arvestasid HA-ga — 2 serverit, mitte 1?
- Kas pilvelahenduse hind on arvutatud 3 aasta peale?
- Miks soovitad HKHK-le just seda varianti? (kirjuta 3-4 lauset)

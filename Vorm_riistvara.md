# Riistvara kavandi vorm

> [!NOTE]
> Loe esmalt: [Juhend_systeemidisain](Juhend_systeemidisain) — mis komponendid süsteem vajab

Kaks osa: (A) dokumenteeri oma praeguse Proxmox VM specs, (B) kavanda Proxmox HA klastri pakkumine, mille ressurss on 20× sinu VM.

---

## A. Oma VM specs — tühi vorm

| Parameeter | Väärtus |
|---|---|
| Masina tüüp | VM (kooli Proxmoxis) |
| Hypervisor | Proxmox VE |
| OS | AlmaLinux / Debian / Ubuntu |
| CPU (tuumade arv) | |
| RAM | |
| Kettaruum (kokku / vaba) | |
| Võrguliidesed (mitu? mis tüüpi?) | |
| IP aadressid | |

**Käsud andmete leidmiseks:**
```bash
uname -a        # OS
lscpu           # CPU tuumad, sagedus
free -h         # RAM
df -h           # kettaruum
ip addr         # võrguliidesed ja IP-d
```

---

## B. Proxmox HA klastri pakkumine

Sinu ülesanne: kirjuta pakkumine Proxmox HA klastrile, kus üks server mahutab **20× sinu VM ressurssi**.

### Ühe serveri miinimumnõuded

| Parameeter | Väärtus | Kuidas arvutasid |
|---|---|---|
| CPU tuumad | sinu VM CPU × 20 | |
| RAM | sinu VM RAM × 20 | |
| Ketas | sinu VM ketas × 20 | |
| Võrguliidesed | **vähemalt 4 × 10 Gbps** | CEPH vajab eraldi võrku |
| Serveri kõrgus | **1U** | Ruumi kokkuhoid serverikapis |

### Mitu serverit klastrisse?

Vaata [Proxmox HA nõudeid](https://pve.proxmox.com/wiki/High_Availability) ja [CEPH klastri juhendit](https://pve.proxmox.com/wiki/Deploy_Hyper-Converged_Ceph_Cluster). Kirjuta oma põhjendus.

| Parameeter | Väärtus |
|---|---|
| Serverite arv klastris | |
| Miks just nii palju? | |

### Serveri pakkumine (üks klastrisse)

Vali **üks** tootja ja kasuta selle ametlikku konfiguraatorit:
- [Dell PowerEdge](https://www.dell.com/en-us/shop/dell-poweredge-servers/sr/servers)
- [HPE ProLiant](https://buy.hpe.com/us/en/compute/rack-servers/c/3328412)
- [Supermicro](https://www.supermicro.com/en/products/rackmount)

| Parameeter | Väärtus | Allikas (link konfiguraatorile) |
|---|---|---|
| Tootja ja mudel | | |
| CPU | | |
| RAM | | |
| Ketas | | |
| Võrguliidesed | | |
| Ühe serveri hind | | |

### Võrguseadmed

Vähemalt **2 manageeritavat ettevõtlusklassi kommutaatorit**, **≥ 10 Gbps**, **≥ 20 porti**. Sobivad tootjad: Cisco, Ubiquiti, Mikrotik. **Ei sobi** TP-Link, D-Link, ega muu SOHO-klassi riistvara.

| Seade | Mudel | Portide arv | Kiirus | Hind | Allikas |
|---|---|---|---|---|---|
| Kommutaator 1 | | | | | |
| Kommutaator 2 | | | | | |

### Kogu maksumus

| Komponent | Kogus | Hind |
|---|---|---|
| Server | | |
| Kommutaator | 2 | |
| **Kokku** | | |

---

## Mõtle

- Miks on kõrgkäideldavus (HA) oluline broneerimissüsteemile?
- Miks ei sobi SOHO-klassi võrguseadmed (TP-Link, D-Link) ettevõtlusklassi klastrile?
- Mis juhtub, kui ühel serveril klastris läheb CPU rikki?

## Allikad

- [Proxmox HA nõuded](https://pve.proxmox.com/wiki/High_Availability)
- [Proxmox CEPH klaster](https://pve.proxmox.com/wiki/Deploy_Hyper-Converged_Ceph_Cluster)
- [Dell PowerEdge konfiguraator](https://www.dell.com/en-us/shop/dell-poweredge-servers/sr/servers)
- [HPE ProLiant konfiguraator](https://buy.hpe.com/us/en/compute/rack-servers/c/3328412)
- [Supermicro serverid](https://www.supermicro.com/en/products/rackmount)

## Kontrolli ennast

- Kas sinu serveri specs = sinu VM × 20?
- Kas serveritel on vähemalt 4× 10 Gbps liidest?
- Kas serverid on 1U kõrgused?
- Kas kommutaatorid on **manageeritavad** (mitte lihtne lülit)?
- Kas kommutaatorid on **ettevõtlusklassi** (Cisco, Ubiquiti, Mikrotik)?
- Kas hinnad tulevad ametlikelt kalkulaatoritelt (allikas märgitud)?

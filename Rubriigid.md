# Rubriigid

Hindamine: **A** (arvestatud) / **Täienda** / **MA** (mittearvestatud)

| Hinne | Mida tähendab |
|---|---|
| **A** | Checklist täidetud, "Mõtle" vastatud, tulemus sisukas |
| **Täienda** | Põhiasi olemas aga midagi olulist puudu. Õpetaja ütleb mis parandada |
| **MA** | Tulemus puudub või on sisuliselt vale |

Parandamine: järgmine päev = 80%, ülejärgmine = 50%, 3+ päeva = 0%.

> [!TIP]
> **Oma lahendus = kõrgem hinne.** Wikis on vormid näidisena — neid ei pea kasutama. Kes teeb oma formaadis, oma diagrammi, oma struktuuriga ja põhjendab oma valikuid, saab tugevama tulemuse kui see kes lihtsalt vormi täidab.

---

## Andmebaasid (Mario, 4 ak.t)

**A:**
- ERD Mermaid süntaksiga, renderib GitHubis
- Vähemalt kolm olemit (spordiala, treening, osaleja) + PK ja FK kõikjal
- Seosed loogilised (1:N, M:N vahetabeliga kus vaja)
- `create.sql`, `insert.sql`, `queries.sql` töötavad serveris
- Vähemalt 5 päringut — SELECT, WHERE, JOIN, GROUP BY

**Täienda:**
- ERD on olemas, aga mõni FK/PK puudub või seos on vale
- SQL töötab osaliselt

**MA:**
- ERD puudub või diagramm ei renderi
- Vale mudel — ei toeta nõutud funktsioone

---

## Linux (Rain, 4 ak.t)

**A:**
- Server (AlmaLinux / Debian / Ubuntu) töötab kooli Proxmoxis, ilma graafilise liideseta
- Staatiline IP, SSH võtmetega, parool-SSH keelatud, root-SSH keelatud
- Tulemüür aktiivne — lubatud SSH (22), MySQL (3306), HTTPS (443)
- Fail2ban paigaldatud ja töötab
- mysqldump + cron backup töötab, taastamine dokumenteeritud

**Täienda:**
- Server töötab, aga üks turvanõue (fail2ban, võtmed, tulemüür) puudub
- Backup töötab, aga taastamine pole testitud

**MA:**
- Server ei tööta või põhiturvalisus puudub täielikult

---

## Riistvara (Rain, 2 ak.t)

**A:**
- Oma VM specs dokumenteeritud (`lscpu`, `free -h`, `df -h`, `ip addr`)
- Proxmox HA CEPH klastri pakkumine: ≥ 20× VM ressurss serveri kohta, 1U, 4× 10 Gbps liidest
- Serverite arv vastab Proxmox HA nõuetele
- 2 manageeritavat ettevõtlusklassi kommutaatorit (≥ 10 Gbps, ≥ 20 porti)
- Hinnad ametlikest kalkulaatoritest (Dell / HPE / Supermicro), allikad näha

**Täienda:**
- Pakkumine on olemas, aga mõni nõue puudub (võrguliidesed, kommutaatorid)

**MA:**
- Pakkumine puudub või seadmed ei vasta ettevõtlusklassi nõuetele

---

## Arvutivõrgud (Anti + Maria, 8 ak.t)

**A:**
- **Süsteemiarhitektuur** `docs/` kaustas — vähemalt 5 komponenti (kasutaja, veebiserver, andmebaas, tulemüür, backup), igaühel roll ja tehnoloogia
- **Võrgudiagramm** koos IP-aadressidega
- **IP-plaan** tabelina (võrk, gateway, võrgumask)
- Tulemüüri analüüs: `ss -plunt` väljund, pordid 80/443/3306 kontrollitud
- Kirjalikud vastused: tulemüüri eesmärk, staatiline vs dünaamiline IP

**Täienda:**
- Arhitektuuriskeem on liiga pealiskaudne (<5 komponenti) või seoseid ei ole
- IP-plaan puudulik

**MA:**
- Diagramm puudub või arusaamatu
- IP-plaani pole

---

## Sport (Kaspar, 2 ak.t)

**A:**
- Vähemalt 5 spordiala kõigi väljadega (nimi, ruum, sagedus, max osalejad, treener)
- Andmed HKHK-põhised, allikas märgitud
- Vähemalt 3 kasutajalugu (1 treener + 1 õpilane + 1 admin)

**Täienda:**
- < 5 spordiala või andmed ilmselgelt väljamõeldud

**MA:**
- Analüüs puudub

---

## Kunsti alused (Liisi, 2 ak.t)

**A:**
- Wireframe `docs/` kaustas (formaat vaba)
- Vähemalt 3 vaadet (avaleht, ajakava, broneerimine)
- **Värvipalett**: vähemalt 3 värvi, mis järgivad värviringi reeglit (analoogsed VÕI komplementaarsed)
- Kirjalik põhjendus: mis reeglit kasutati ja miks

**Täienda:**
- Wireframe on olemas, aga värvid on juhuslikud või põhjendus puudub

**MA:**
- Wireframe puudub või < 3 vaadet

---

## Matemaatika (Andre-Hannes, 2 ak.t)

**A:**
- `trennianalyys.xlsx` — tabel vähemalt 3 spordiala × 4 nädalat
- Vähemalt 2 arvutust (valemid nähtavad), nt keskmine osalejate arv, hõivatuse %
- Vähemalt 1 graafik (tulpdiagramm või joondiagramm)
- Lühike selgitus (5-10 lauset): mida graafik näitab, mis on hea/halb muster

**Täienda:**
- Tabel ja graafik olemas, aga arvutuste valemid puuduvad või selgitus liiga lühike

**MA:**
- Analüüs puudub või arvutused on valed

---

## Eesti keel (Merle Z, 4 ak.t)

**A:**
- Kasutajajuhend samm-sammult, arusaadav mittetehnilisele inimesele
- Tehniline kirjeldus (~300 sõna), viited ERD-le ja arhitektuurile
- Õigekiri ja terminid järjepidevad — korrektne lauseehitus, tekst lühike ja konkreetne

**Täienda:**
- Sisu olemas, aga mitmed õigekirjavead või vastuolud terminites

**MA:**
- Tekstis esineb hulgaliselt õigekirjavigu, sisust raske aru saada

---

## Inglise keel (Liis, 2 ak.t)

**A:**
- README inglise keeles (overview, architecture, setup, ~300 sõna)
- Korrektne tehniline sõnavara ja grammatika

**Täienda:**
- Sisu olemas, aga palju grammatikavigu või sõnavara on ebatäpne

**MA:**
- README puudub või tekst on masintõlkena arusaamatu

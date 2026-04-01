# Juhend: Linux serveri paigaldamine ja seadistamine

## Mis see on

Server on arvuti mis töötab 24/7 ja teenindab teisi arvuteid. Sa paigaldad Ubuntu Serveri virtuaalmasinasse (VM), lood kasutajad ja seadistad põhiturvalisuse.

## Põhimõisted

**Virtuaalmasin (VM)** — arvuti arvuti sees. VirtualBox loob "virtuaalse arvuti" sinu pärisarvuti sisse.

**SSH (Secure Shell)** — viis kuidas saad serveriga ühendust võtta terminali kaudu. Käsud käivituvad serveris, mitte sinu arvutis.

**Root kasutaja** — serveri "jumala" kasutaja, saab kõike teha. Igapäevaseks tööks EI KASUTA — üks vale käsk võib kogu serveri rikkuda.

**Tulemüür (firewall)** — otsustab mis ühendused pääsevad serverisse. Lubad ainult vajalikud pordid, kõik muu kinni.

---

## Mida pead tegema

Sinu ülesanne on leida kuidas seda teha — kasuta allikaid allpool:

- [ ] **VirtualBox** paigaldada oma arvutisse
- [ ] **Ubuntu Server 24.04 LTS** alla laadida ja VM-i paigaldada
- [ ] **Eraldi kasutaja** luua (mitte root igapäevaseks tööks)
- [ ] **Root SSH** keelata (`PermitRootLogin no`)
- [ ] **Tulemüür (ufw)** seadistada — ainult pordid 22 (SSH) ja 3306 (MySQL)
- [ ] **SSH ühendus** testida oma arvutist VM-i

---

## Kust abi leida

**Tarkvara allalaadimine:**
- VirtualBox: https://www.virtualbox.org/wiki/Downloads
- Ubuntu Server 24.04 LTS: https://ubuntu.com/download/server

**Juhendid:**
- [Ubuntu Server ametlik dok](https://ubuntu.com/server/docs) — ametlik allikas
- [DigitalOcean — Initial Server Setup with Ubuntu](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu) — populaarne algajatele sobiv juhend inglise keeles
- [VirtualBox User Manual](https://www.virtualbox.org/manual/) — VM seadistamine

**Mida otsida kui jääd kinni:**
- "How to install Ubuntu Server 24.04 on VirtualBox"
- "How to create a new user with sudo on Ubuntu"
- "How to disable root SSH login Ubuntu"
- "How to configure ufw firewall Ubuntu"
- "How to find VM IP address Ubuntu VirtualBox"

**AI kasutamine:**
Küsi AI-lt konkreetset käsku — nt "Mis käsk keelab root SSH sisselogimise Ubuntu serveris?" Aga testi alati ise kas see töötab.

---

## Kontrolli enne esitamist

- Kas saad SSH-ga sisse oma kasutajaga?
- Kas root SSH on keelatud? (proovi: `ssh root@ip` — peab keelduma)
- Kas `ufw status` näitab ainult porte 22 ja 3306?
- Kas dokumenteerisid kõik sammud ja käsud taski faili?

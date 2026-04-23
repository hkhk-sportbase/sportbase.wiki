# Juhend: Linuxi serveri paigaldamine ja seadistamine

## Mis see on

Server on arvuti mis töötab 24/7 ja teenindab teisi arvuteid. Sa paigaldad Linuxi kooli Proxmoxi virtuaalmasinasse (VM), lood kasutaja ja seadistad põhiturvalisuse.

## Põhimõisted

**Virtuaalmasin (VM)** — arvuti arvuti sees. Kooli Proxmox jooksutab kõikide õpilaste VM-e ühes füüsilises serveris.

**SSH (Secure Shell)** — viis kuidas saad serveriga ühendust võtta terminali kaudu. Käsud käivituvad serveris, mitte sinu arvutis.

**SSH võtmepaar** — avalik + privaatne võti. Avalik läheb serverisse, privaatne jääb sinu arvutisse. Turvalisem kui parool.

**Root kasutaja** — serveri "jumala" kasutaja, saab kõike teha. Igapäevaseks tööks EI KASUTA — üks vale käsk võib kogu serveri rikkuda.

**Tulemüür** — otsustab mis ühendused pääsevad serverisse. Lubad ainult vajalikud pordid, kõik muu kinni.

**Fail2ban** — programm mis blokeerib IP-d, millest tuleb palju ebaõnnestunud sisselogimiskatseid.

---

## Mida pead tegema

Sinu ülesanne on leida kuidas seda teha — kasuta allikaid allpool:

- [ ] **Kooli Proxmoxi** sisse logida (oma kasutajanimi ja parool)
- [ ] **Linux** paigaldada omale sinule eraldatud tühja VM-i — valid AlmaLinux, Debian või Ubuntu. **Ilma graafilise liideseta!**
- [ ] **Staatiline IP** seadistada oma NAT-võrgus (10.0.X.0/24)
- [ ] **Eraldi kasutaja** luua (mitte root igapäevaseks tööks)
- [ ] **SSH võtmepaariga** sisselogimine oma õppelabori klientmasinast
- [ ] **Parooliga SSH** keelata (`PasswordAuthentication no`)
- [ ] **Root SSH** keelata (`PermitRootLogin no`)
- [ ] **Tulemüür** seadistada — lubatud pordid: SSH (22), MySQL (3306), HTTPS (443)
- [ ] **Fail2ban** paigaldada — peale teist ebaõnnestunud SSH katset blokeerib IP

---

## Erinevused OS-ide vahel

| Asi | AlmaLinux | Debian | Ubuntu |
|---|---|---|---|
| Pakihaldur | `dnf` | `apt` | `apt` |
| Võrgukonfiguratsioon | NetworkManager (`nmtui`) | `/etc/network/interfaces` | `netplan` (YAML) |
| Tulemüür | `firewalld` (`firewall-cmd`) | `ufw` | `ufw` |
| SSH teenuse nimi | `sshd` | `ssh` | `ssh` |

**Nõuanne:** vali üks, ära proovi kõiki. Juhend mille sa kirjutad peab sellele OS-ile vastama.

---

## Kust abi leida

**Juhendid mille Rain andis (koolimaja kohtvõrgus):**
- Kooli Proxmoxi ligipääs
- Linuxi paigaldus (Alma, Debian, Ubuntu näidetel)
- Linuxi võrguseaded
- Linuxi serveri turvamine

**Ametlikud allikad:**
- [Ubuntu Server Guide](https://ubuntu.com/server/docs)
- [Debian Administrator's Handbook](https://debian-handbook.info/)
- [AlmaLinux Wiki](https://wiki.almalinux.org/)
- [DigitalOcean — Initial Server Setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu)

**Mida otsida kui jääd kinni:**
- "How to install [Alma/Debian/Ubuntu] Server minimal"
- "How to set static IP [Alma/Debian/Ubuntu]"
- "How to configure SSH keys Linux"
- "How to disable root SSH login"
- "How to configure ufw firewall" VÕI "firewalld allow port"
- "How to install fail2ban [Alma/Debian/Ubuntu]"

**AI kasutamine:**
Küsi AI-lt konkreetset käsku — nt "Mis käsk keelab root SSH sisselogimise Ubuntu serveris?" Aga testi alati ise kas see töötab.

---

## Kontrolli enne esitamist

- Kas server käivitub?
- Kas `ip a` näitab sinu valitud staatilist IP-d?
- Kas saad SSH võtmega sisse (parooli ei küsita)?
- Kas parooliga SSH sisselogimine on keelatud (`ssh parooliga` peab keelduma)?
- Kas root SSH on keelatud?
- Kas tulemüür näitab ainult pordid 22, 3306, 443?
- Kas fail2ban on aktiivne (`systemctl status fail2ban`)?
- Kas dokumenteerisid kõik sammud taski faili?

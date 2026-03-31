# Juhend: Linux serveri paigaldamine ja seadistamine

## Mis see on

Server on arvuti mis töötab 24/7 ja teenindab teisi arvuteid. Sinu andmebaas elab serveris. Sa paigaldad Ubuntu Serveri virtuaalmasinasse (VM), lood kasutajad ja seadistad põhiturvalisuse.

## Miks see oluline on

Andmebaas vajab kohta kus elada. Kui server on seadistamata või ebaturvaline, siis:
- keegi võib sinu andmed ära kustutada
- server kukub ja keegi ei tea miks
- keegi pääseb ligi kes ei peaks

## Põhimõisted

### Virtuaalmasin (VM)

VM on arvuti arvuti sees. Sa kasutad VirtualBoxi mis loob "virtuaalse arvuti" sinu pärisarvuti sisse. Seal jookseb Ubuntu Server eraldi operatsioonisüsteem.

### SSH (Secure Shell)

SSH on viis kuidas saad serveriga ühendust võtta terminali kaudu. Sa kirjutad käsud oma arvutis aga need käivituvad serveris.

```
ssh kasutajanimi@serveri-ip-aadress
```

### Root kasutaja

Root on serveri "jumala" kasutaja — saab kõike teha. Igapäevaseks tööks EI KASUTA root kasutajat, sest üks vale käsk võib kogu serveri ära rikkuda. Sellepärast lood eraldi kasutaja.

### Tulemuur (firewall)

Tulemüür otsustab mis ühendused pääsevad serverisse ja mis mitte. Sa lubad ainult need pordid mida vaja (SSH ja MySQL), kõik muu on kinni.

## Sammud

### 1. VirtualBoxi paigaldamine

Kui sul pole VirtualBoxi:
- Laadi alla: https://www.virtualbox.org/wiki/Downloads
- Paigalda oma operatsioonisüsteemile (Windows/Mac/Linux)

### 2. Ubuntu Serveri allalaadimine

Laadi alla Ubuntu Server 24.04 LTS ISO:
- https://ubuntu.com/download/server
- Vali "Manual installation" -> "Download Ubuntu Server"

### 3. VM loomine VirtualBoxis

1. Ava VirtualBox -> "New"
2. Name: sportbase-server
3. Type: Linux, Version: Ubuntu 64-bit
4. RAM: 2048 MB (2 GB)
5. Hard disk: Create a virtual hard disk -> VDI -> Dynamically allocated -> 20 GB
6. "Create"

Enne kaivitamist:
1. Settings -> Storage -> Controller: IDE -> Lisa Ubuntu ISO
2. Settings -> Network -> Adapter 1: NAT (internet jaoks)
3. Settings -> Network -> Adapter 2: Host-only Adapter (et sa saaksid SSH-ga ühenduda)

### 4. Ubuntu paigaldamine

1. Kaivita VM
2. Vali "Install Ubuntu Server"
3. Keel: English
4. Keyboard: Estonian
5. Network: vaikimisi (DHCP)
6. Storage: Use an Entire Disk
7. Your name: sportbase-admin (või oma valik)
8. Server name: sportbase
9. Username: sportbase-admin
10. Password: kirjuta üles! Parooli EI SAA hiljem taastada.
11. Install OpenSSH server: JAH (linnuke peale)
12. Oota kuni paigaldab -> Reboot

### 5. Esimene sisselogimine

Pärast taaskäivitust logi sisse oma kasutajaga.

Uuenda süsteem:
```
sudo apt update
sudo apt upgrade -y
```

### 6. Eraldi kasutaja loomine

```
sudo adduser sportbase
sudo usermod -aG sudo sportbase
```

Nüüd on sul kaks kasutajat:
- sportbase-admin (paigaldamise kasutaja)
- sportbase (igapäevane kasutaja, sudo õigustega)

### 7. Root SSH keelamine

```
sudo nano /etc/ssh/sshd_config
```

Leia rida mis sisaldab "PermitRootLogin" ja muuda:
```
PermitRootLogin no
```

Salvesta: Ctrl+O, Enter, Ctrl+X

Taaskaivita SSH teenus:
```
sudo systemctl restart sshd
```

### 8. Tulemüüri seadistamine

```
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 3306/tcp  # MySQL
sudo ufw enable
```

Tulemüür küsib kinnitust — kirjuta "y".

Kontrolli:
```
sudo ufw status
```

Peaks näitama:
```
22/tcp    ALLOW   Anywhere
3306/tcp  ALLOW   Anywhere
```

### 9. SSH ühenduse testimine

Ava oma pärisarvutis terminal (mitte VM-is) ja proovi:

```
ssh sportbase@[serveri-ip]
```

IP aadressi saad teada VM-is:
```
ip addr show
```

Vaata Host-only adapteri aadressi. NB! Sinu liidese nimi võib olla erinev (nt `enp0s8`, `eth1`, `enp0s3`). Otsi aadressi mis algab `192.168.`

## Levinud vead

1. SSH ei ühenda — kontrolli kas VM-i Network Adapter 2 on "Host-only"
2. "Permission denied" — kontrolli kas kasutajanimi ja parool on õiged
3. ufw lukustab sind välja — kui keelad pordi 22, ei saa enam SSH-ga ligi. Paranda VM-i konsoolis
4. ISO jääb kinni — Settings -> Storage -> eemalda ISO pärast paigaldamist

## Kontroll-küsimused

- Kas sa saad SSH-ga sisse oma kasutajaga?
- Kas root SSH on keelatud? (proovi: ssh root@ip — peab keelduma)
- Kas tulemüür on aktiivne ja näitab ainult porte 22 ja 3306?

## Allikad

- Ubuntu Server docs: https://ubuntu.com/server/docs
- DigitalOcean juhend: https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu
- VirtualBox docs: https://www.virtualbox.org/manual/
- AI prompt: "Kuidas seadistada Ubuntu serverit esimest korda? Mis sammud on vajalikud turvalisuse jaoks?"

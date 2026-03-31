# Sõnastik — tehnilised terminid

Kõik olulised terminid mis projekti jooksul ette tulevad. Eesti + inglise keeles koos lühikese selgitusega.

---

## Andmebaas ja andmemudel

| Termin | English | Selgitus |
|--------|---------|----------|
| Andmebaas | Database (DB) | Struktureeritud andmete kogum mis on salvestatud serveris |
| Tabel | Table | Andmebaasi osa mis hoiab ühte tüüpi andmeid (nt "spordialad") |
| Väli / veerg | Field / Column | Tabeli üks andmetulp (nt "nimi", "email") |
| Rida / kirje | Row / Record | Üks konkreetne andmekomplekt tabelis |
| Primaarvõti | Primary Key (PK) | Unikaalne number mis eristab iga rida tabelis (tavaliselt "id") |
| Võõtisvõti | Foreign Key (FK) | Väli mis viitab teise tabeli primaarvõtmele — loob seose |
| ERD | Entity-Relationship Diagram | Andmebaasi visuaalne joonis mis näitab tabeleid ja seoseid |
| Seos | Relationship | Ühendus kahe tabeli vahel (nt 1:N, M:N) |
| Päring | Query | SQL käsk mis küsib andmebaasist andmeid |
| JOIN | JOIN | SQL käsk mis ühendab andmeid mitmest tabelist |
| mysqldump | mysqldump | Programm mis teeb andmebaasist varukoopia (backup) |

## Server ja Linux

| Termin | English | Selgitus |
|--------|---------|----------|
| Server | Server | Arvuti mis töötab 24/7 ja teenindab teisi arvuteid |
| Virtuaalmasin | Virtual Machine (VM) | "Arvuti arvuti sees" — eraldi operatsioonisüsteem sinu arvutis |
| VirtualBox | VirtualBox | Programm mis loob ja haldab virtuaalmasinaid |
| SSH | Secure Shell | Turvaline viis serveriga ühenduse loomiseks terminali kaudu |
| Root kasutaja | Root user | Serveri administraator — saab kõike teha (ohtlik igapäevaseks kasutamiseks) |
| sudo | sudo | Käsk mis annab tavakasutajale ajutiselt admin-õigused |
| Tulemüür | Firewall | Programm mis otsustab milline liiklus pääseb serverisse |
| UFW | Uncomplicated Firewall | Ubuntu tulemüüri haldustööriist |
| Port | Port | "Uks" serveris — iga teenus kasutab oma porti (SSH = 22, MySQL = 3306) |

## Võrgud ja arhitektuur

| Termin | English | Selgitus |
|--------|---------|----------|
| IP-aadress | IP Address | Arvuti unikaalne aadress võrgus (nt 192.168.1.10) |
| Alamvõrk | Subnet | Võrgu osa — rühmitab seadmeid (nt 192.168.1.0/24) |
| DHCP | Dynamic Host Configuration Protocol | Teenus mis jagab automaatselt IP-aadresse |
| DNS | Domain Name System | Tõlgib domeeninimed (sportbase.hkhk.local) IP-aadressideks |
| NAT | Network Address Translation | Võimaldab sisemine võrguaadress tõlkida väliseks (internet) |
| Arhitektuuriskeem | Architecture diagram | Joonis mis näitab süsteemi komponente ja nende suhtlust |

## Süsteemidisain ja haldus

| Termin | English | Selgitus |
|--------|---------|----------|
| SLA | Service Level Agreement | Kokkulepe mis määrab süsteemi käideldavuse taseme (nt 99%) |
| Downtime | Downtime | Aeg mil süsteem ei tööta |
| RTO | Recovery Time Objective | Maksimaalne lubatud taastamisaeg pärast rikket |
| RPO | Recovery Point Objective | Maksimaalne lubatud andmekadu (nt 24h = viimase öö backup) |
| Backup | Backup / Varukoopia | Andmetest tehtud koopia juhuks kui originaal kaob |
| Cron | Cron | Linux ajastaja mis käivitab skripte kindlal ajal (nt iga öö kell 02:00) |
| Koormus | Load | Süsteemi kasutusintensiivsus (kasutajate arv, päringud sekundis) |

## Git ja GitHub

| Termin | English | Selgitus |
|--------|---------|----------|
| Hoidla (repo) | Repository | Projekti kaust koos kõigi failide ja versioonide ajalooga |
| Haru (branch) | Branch | Eraldi tööjoon kus saad muudatusi teha ilma põhiversiooni mõjutamata |
| Salvestus (commit) | Commit | Muudatuste salvestamine koos kirjeldava sõnumiga |
| Üleslükkamine (push) | Push | Commitide saatmine GitHubi serverisse |
| Tõmbepalve (PR) | Pull Request | Palve oma haru muudatused põhiharusse (main) üle viia |
| Liitmine (merge) | Merge | Haru muudatuste liitmine teise haruga |
| Main | Main branch | Põhiline haru (branch) kus on kõik valmis töö |
| Kloonimine (clone) | Clone | Hoidla kopeerimine GitHubist oma arvutisse |
| GitHub Classroom | GitHub Classroom | Õpetaja tööriist mis loob igale õpilasele automaatselt oma hoidla (repo) |

## Kasutajaliides (UI)

| Termin | English | Selgitus |
|--------|---------|----------|
| Wireframe | Wireframe | Kasutajaliidese struktuurne joonis (mitte ilus disain, vaid paigutus) |
| Kasutajalugu | User Story | Lühike kirjeldus mida kasutaja tahab teha (nt "Mina kui treener tahan...") |
| Vaade | View | Üks ekraanikuva/lehekülg rakenduses |

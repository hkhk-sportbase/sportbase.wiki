# Dokumentatsiooni vormid

> [!IMPORTANT]
> Dokumentatsioon peab kirjeldama SINU süsteemi. Kirjuta oma süsteemi kohta — ära kopeeri näitest!

---

## Näide — Lillede poe kasutajajuhend (katkend)

> [!WARNING]
> Lillede poe näide — kuidas struktuur välja näeb. Spordibaasi kohta kirjutad ise!

```markdown
# Lillede Poe Broneerimissüsteem — Kasutajajuhend

## 1. Mis see süsteem on
Lillede Poe veebileht võimaldab tellida lilli interneti kaudu.
Saad valida toote, lisada aadressi ja jälgida tellimuse staatust.

## 2. Kuidas sisse logida
1. Ava brauser → mine aadressile `lillede-pood.ee`
2. Kliki "Logi sisse" (üleval paremal nurgas)
3. Sisesta oma e-posti aadress ja parool
4. Esimesel korral — registreeru: kliki "Loo konto"

## 3. Tellimuse tegemine
1. Kliki menüüs "Kataloog"
2. Vali toode (nt "Punased roosid × 10")
3. Sisesta tarneaadress ja soovitud kuupäev
4. Kliki "Kinnita tellimus" → saad kinnituse e-postiga

## 4. Korduma kippuvad küsimused
**Mis siis kui toode on otsas?**
Kui valitud kogus pole saadaval, näed punast teadet "Laost otsas".
Vali teine toode või võta ühendust telefonil 5XX XXXX.
```

*Florist mõtles: kelle jaoks see juhend on? Klient kes esimest korda kasutab. Ta ei tea, mis on "andmebaas" — kirjuta lihtsas keeles, samm-sammult.*

---

## Eesti keel — kasutajajuhend

### Tühi vorm

```markdown
# [Sinu süsteemi nimi] — Kasutajajuhend

## 1. Mis see süsteem on
*(1-2 lauset lihtsas keeles — mitte tehniline!)*

## 2. Kuidas sisse logida
*(sammhaaval, täpne — iga klõps loeb)*

## 3. Kasutamine

### Ajakava vaatamine
*(kuidas leida treeninguid)*

### Broneerimise tegemine
*(samm-sammult)*

### Broneeringu tühistamine
*(kuidas ja millal saab)*

## 4. Korduma kippuvad küsimused
*(3-5 küsimust vastustega — mis võib valesti minna?)*

## 5. Abi saamine
*(kuhu pöörduda probleemide korral)*
```

---

## Eesti keel — tehniline kirjeldus (~300 sõna)

### Tühi vorm

```markdown
# [Sinu süsteemi nimi] — Tehniline kirjeldus

## 1. Süsteemi ülevaade
*(mis süsteem, kellele, mis eesmärk — 2-3 lauset)*

## 2. Arhitektuur
*(komponendid, kuidas suhtlevad — viita arhitektuuriskeemile)*

## 3. Andmebaas
*(tabelid, seosed — viita ERD-le)*

## 4. Server
*(OS, konfiguratsioon, turvalisus)*

## 5. Võrk
*(IP, DNS, tulemüür — viita võrgudiagrammile)*

## 6. Backup
*(strateegia, sagedus, taastamine)*

## 7. Teadaolevad piirangud
*(mis ei tööta, mis vajab edasiarendust)*
```

---

## Inglise keel — README (~300 sõna)

### Tühi vorm

```markdown
# [System Name]

## Overview
*(What the system does, who it's for — 2-3 sentences)*

## Architecture
*(Components, how they interact — link to diagram)*

## Database
*(Tables, relationships — link to ERD)*

## Installation
*(How to set up the system from scratch)*

## Configuration
*(Server, network, database settings)*

## Backup & Recovery
*(Strategy, schedule, how to restore)*

## Known Limitations
*(What doesn't work yet)*
```

---

## Mõtle

- Kas kasutajajuhend on arusaadav kellelegi kes SINU süsteemi EI tunne?
- Kas tehniline kirjeldus viitab SINU ERD-le ja arhitektuurile?
- Lase kaasõpilasel kasutajajuhendit lugeda — kas ta saab aru ilma küsimata?
- Kas ingliskeelne README on grammatiliselt korrektne?

## Allikad

- [Google Technical Writing Guide](https://developers.google.com/tech-writing) — kuidas kirjutada tehnilist dokumentatsiooni
- AI prompt EE: "Kontrolli minu teksti grammatikat ja stiili. Ära muuda sisu, ainult keelt."
- AI prompt EN: "Check my English text for grammar. Keep the technical terms. Don't change the content."
- AI prompt: "Mis peaks olema hea kasutajajuhendi struktuur? Nimeta põhiosad."

# Dokumentatsiooni vormid

> [!IMPORTANT]
> Kirjuta SINU süsteemi kohta. Ära kopeeri näitest — struktuur on näidis, sisu pead ise tegema.

Kolm dokumenti: kasutajajuhend (EE) + tehniline kirjeldus (EE) + README (EN).

---

## Mida pead katma

### Kasutajajuhend (eesti keeles)
Mittetehnilisele inimesele — samm-sammult:
- Mis see süsteem on (1-2 lauset)
- Kuidas sisse logida
- Põhitegevused (ajakava, broneerimine, tühistamine)
- Korduma kippuvad küsimused
- Kuhu pöörduda abi saamiseks

### Tehniline kirjeldus (eesti keeles, ~300 sõna)
IT-spetsialistile — viita oma teistele dokumentidele:
- Süsteemi ülevaade
- Arhitektuur (viide `docs/arhitektuur.png`)
- Andmebaas (viide ERD-le)
- Server + võrk + tulemüür
- Backup strateegia
- Teadaolevad piirangud

### README (inglise keeles, ~300 sõna)
- Overview, Architecture, Database, Installation, Configuration, Backup & Recovery, Known Limitations

---

## Näide — Lillede poe kasutajajuhend (katkend)

> [!WARNING]
> Lillede poe näide — struktuur on sama, sisu pead ise kirjutama SINU süsteemi kohta.

**Kelle jaoks?** Klient kes esimest korda kasutab. Ära kasuta tehnilisi termineid.

```
# Lillede Poe — Kasutajajuhend

## Mis see on
Veebileht kus saad tellida lilli ilma poodi tulemata.

## Kuidas sisse logida
1. Mine aadressile lillede-pood.ee
2. Kliki "Logi sisse" (üleval paremal)
3. Sisesta e-post ja parool

## Tellimuse tegemine
1. Kliki "Kataloog" → vali toode
2. Sisesta tarneaadress ja kuupäev
3. Kliki "Kinnita" → saad kinnituse e-postiga

## KKK
Toode on otsas? → vali teine või helista 5XX XXXX
```

---

## Mõtle

- Kas kasutajajuhendist saab aru keegi kes sinu süsteemi EI tunne?
- Kas tehniline kirjeldus viitab SINU ERD-le ja arhitektuurile?
- Lase kaasõpilasel lugeda — kas ta saab aru ilma küsimata?

## Allikad

- [Google Technical Writing Guide](https://developers.google.com/tech-writing) — kuidas kirjutada tehnilist dokumentatsiooni
- AI prompt EE: "Kontrolli minu teksti grammatikat ja stiili. Ära muuda sisu."
- AI prompt EN: "Check my English grammar. Keep technical terms. Don't change content."

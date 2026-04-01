# Koormuse arvutuste vorm

> [!NOTE]
> Loe esmalt: [Juhend_koormused](https://github.com/hkhk-sportbase/sportbase/wiki/Juhend_koormused) — kuidas arvutada samm-sammult, mõisted, näide

Siin arvutad kui palju süsteem peab kandma. See ütleb millist serverit vaja on.

---

## Näide — Lillede poe koormuse arvutus

> [!WARNING]
> Lillede poe näide — et näidata KUIDAS arvutada. Spordibaasi arvutad ise!

**Küsimus:** Mitu kasutajat korraga? Millal on tipptund?

Lillede poel on 50 püsiklienti + 3 florist + 1 admin = **54 kasutajat**.

Tipptund: **14. veebruar (sõbrapäev)** — 80% klientidest tahab tellimuse kinnitada sama päeva hommikul.
Samaaegne kasutajate arv tipptunnil: 54 × 30% ≈ **~16 kasutajat korraga**.

### 1. Kasutajate arv

| Parameeter | Väärtus | Kuidas arvutasin |
|---|---|---|
| Registreeritud kasutajaid kokku | ~54 | 50 klienti + 3 florist + 1 admin |
| Maksimaalselt samaaegseid kasutajaid | ~16 | 30% klientidest tipptunnil = sõbrapäev hommik |
| Tüüpiline samaaegne kasutajate arv | ~5 | Tavapäeval harv kasutus |
| Tipptund | 14. veebruar 09:00-10:00 | Kõik kinnitavad sõbrapäeva tellimuseid |

### 2. Andmemaht

*Florist arvas iga tabeli jaoks: mitu rida aastas? Kui suur üks rida?*

| Tabel | Ridade arv (aasta) | Ühe rea suurus (hinnang) | Tabel kokku |
|---|---|---|---|
| tooted | 30 | ~200 B | 6 KB |
| kliendid | 200 | ~300 B | 60 KB |
| tellimused | 2000 | ~150 B | 300 KB |
| **Kokku** | | | **~366 KB** |

*Järeldus: andmemaht on väga väike. Isegi odav VPS mahutab.*

### 3. Päringute koormus

| Tegevus | Päringuid sekundis (tipptunnil) | Miks just nii palju? |
|---|---|---|
| Kataloogi vaatamine | ~3/s | Kõik kliendid sirvivad samaaegselt |
| Tellimuse esitamine | ~1/s | Üks klient minutis |
| Admin aruanne | ~0.1/s | Harv tegevus |

### 4. Serveri nõuded

| Parameeter | Minimaalne | Soovituslik | Põhjendus |
|---|---|---|---|
| CPU | 1 tuum | 2 tuuma | Väike koormus, aga OS vajab samuti |
| RAM | 512 MB | 1 GB | MySQL puhver + PHP + OS |
| Kettaruum | 5 GB | 10 GB | Andmed väikesed, aga logid kasvavad |

---

## Sinu ülesanne — täida ise

> [!IMPORTANT]
> Sinu numbrid peavad tulema SINU spordibaasi analüüsist (Task 1.1). Põhjenda iga arvu!

### 1. Kasutajate arv

| Parameeter | Väärtus | Kuidas arvutasid |
|---|---|---|
| Registreeritud kasutajaid kokku | | |
| Maksimaalselt samaaegseid kasutajaid | | |
| Tüüpiline samaaegne kasutajate arv | | |
| Tipptund | | |

### 2. Andmemaht

| Tabel | Ridade arv (aasta) | Ühe rea suurus (hinnang) | Tabel kokku |
|---|---|---|---|
| | | | |
| | | | |
| **Kokku** | | | |

*Abiks: INT = 4 B, VARCHAR(100) = kuni 100 B, DATE = 3 B*

### 3. Päringute koormus

| Tegevus | Päringuid sekundis (tipptunnil) | Päringu keerukus |
|---|---|---|
| | | |
| | | |

### 4. Serveri nõuded

| Parameeter | Minimaalne | Soovituslik | Põhjendus |
|---|---|---|---|
| CPU | | | |
| RAM | | | |
| Kettaruum | | | |

---

## Mõtle

- Millal on HKHK spordibaasi tipptund? (vahetund? esmaspäev hommik? enne jõule?)
- Kas andmemaht vastab sinu ERD tabelitele — kas kõik tabelid on arvestatud?
- Kas server specs vastavad arvutustele — mis juhtub kui serveri RAM on väiksem kui vajad?

## Allikad

- [Sõnastik](https://github.com/hkhk-sportbase/sportbase/wiki/Sonastik) — tipptund, samaaegne kasutaja, päring
- Kalkulaator: rea suurus = veergude andmetüüpide summa
- AI prompt: "Selgita lihtsalt mis on andmebaasi päring ja kui palju päringuid MySQL suudab sekundis teha"
- AI prompt: "Mis on server RAM-i puhver MySQL-is ja miks see oluline on?"

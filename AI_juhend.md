# AI kasutamise juhend

AI (ChatGPT, Claude, Copilot) on **lubatud**. Aga mitte kopimasin.

---

## 3 reeglit

1. **Loe** hoolega, mida AI vastab
2. **Kontrolli** — kas see on tõsi? (testi serveris, võrdle ametliku allikaga)
3. **Seleta** enda sõnadega — kui ei oska, pole õppinud

Kui õpetaja küsib "miks sa nii tegid?" ja sa ei oska vastata → sa ei ole seda õppinud.

---

## Kus AI aitab ✅

- SQL, Linux käsu süntaks
- Mõistete selgitamine ("mis on foreign key?")
- Keelekontroll (EE/EN grammatika)
- Vigade otsimine koodis

## Kus AI ei aita ❌

- **"Mõtle" küsimused** — need on SINU projekti kohta
- **Põhjendused** — miks SA selle valisid
- **HKHK andmed** — AI ei tea meie spordialasid
- **Hinnad** — AI andmed on aegunud

---

## Kui kasutad AI abi → maini seda

> Kui kasutad AI abi — kirjuta kus, milleks, mida kontrollisid.

Näitab: oskad allikaid kasutada, mõtled kriitiliselt, vastutad ise.

### Näited

**Commit sõnumis:**
```
paev2-task2: 5 SQL päringut (AI abi JOIN-i süntaksi kontrolliks)
```

**Issue kommentaaris:**
```
Mis tegin: ERD 4 tabeliga, Mermaid.
AI abi: Claude vihjas struktuurile, tabelid ja seosed kavandasin ise.
```

**Koodi kommentaarina:**
```bash
# AI abi: ChatGPT aitas find -mtime parameetriga
# Testisin tühjas kataloogis enne cron'i
```

**Dokumendi lõpus:**
```
## AI kasutamine
ChatGPT — README inglise keele grammatika kontrolliks.
Tehnilised otsused minu omad.
```

---

## Hea prompt — kolm taset

**Algaja** — küsi selgitust:
```
Mis vahe on CHAR ja VARCHAR? Millal kumba?
```

**Keskmine** — küsi konkreetset probleemi:
```
Kuidas teen JOIN + GROUP BY, et näha iga treeningu osalejate arvu?
```

**Kõrgem** — küsi vihjeid, mitte valmis lahendust:
```
Mis komponendid on broneerimissüsteemil?
Nimeta, ära kirjuta dokumenti valmis.
```

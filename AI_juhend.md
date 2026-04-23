# AI kasutamise juhend

AI on tööriist, mitte lahendus. Siin on konkreetsed reeglid millal ja kuidas.

---

## ⭐ Kõige olulisem reegel

> **Loe hoolega, mida AI sulle vastab.**
> **Kontrolli, kas see on tõsi** (testi serveris, võrdle ametliku allikaga, proovi ise).
> **Seleta enda sõnadega** — kui sa ei oska selgitada, sa ei ole õppinud.

Kui sa lihtsalt kopeerid AI vastuse → sa ei õpi midagi, ja õpetaja küsimusele "miks nii?" sa ei oska vastata.

---

## Kus AI AITAB

| Olukord | Näidisprompt | Mida kontrollid |
|---|---|---|
| SQL süntaks | "Mis on MySQL süntaks CREATE TABLE käsule koos FOREIGN KEY-ga?" | Proovi käsk serveris — kas töötab? |
| Linux käsk | "Kuidas seadistada cron job mis käivitub iga päev kell 2 öösel?" | Käivita `crontab -l` — kas on sees? |
| Mõiste selgitus | "Selgita mis on primaarvõti ja võõrvõti andmebaasis" | Võrdle oma ERD-ga — kas sul on iga tabelis PK? |
| Dokumendi struktuur | "Mis peaks sisalduma süsteemiarhitektuuri dokumendis?" | Võrdle wiki vormiga — kas kattub? |

## Kus AI EI AITA

| Olukord | Miks | Mida teed selle asemel |
|---|---|---|
| "Mõtle" küsimused | Need on SINU projekti kohta — AI ei tea miks SA valisid just need tabelid | Kirjuta ise, oma sõnadega |
| HKHK spordibaasi andmed | AI ei tea HKHK tegelikke spordialasid ja ruume | Küsi Kasparilt või vaata kooli kodulehte |
| Riistvara hinnad | AI andmed on aegunud | Vaata Dell, HPE, Supermicro ametlikke konfiguraatoreid |
| Sinu serveri seisund | AI ei näe sinu serverit | Käivita käsk ise ja loe tulemust |

---

## AI kasutamine ei ole keelatud — aga pead sellest teatama

AI (ChatGPT, Claude, Copilot vms) on **lubatud abivahend**. Aga:

> **Kui kasutad AI abi millegi tegemiseks — mainid seda oma töös.**

**Miks?**
- See näitab, et oskad allikaid kasutada — AI on samasugune allikas nagu raamat või veebileht
- See näitab, et mõtled kriitiliselt — sa ei kopeerinud, vaid kontrollisid ja valisid
- See näitab, et mõistad oma vastutust — **lõplik otsus ja lõpptöö on sinu oma**
- See on aus — professionaalses töös mainitakse alati allikaid

**Mida tähendab "mainida":**
- Kirjutad **mis tööriista** kasutasid (ChatGPT, Claude, Copilot)
- Kirjutad **mille jaoks** (nt "SQL päringu süntaksi kontrolliks")
- Kirjutad **mida kontrollisid/muutsid** (nt "kontrollisin päringu töötamist andmebaasis")

---

## Kuidas mainida AI kasutamist — näited

### Näide 1 — Commit sõnumis

```
paev2-task2: queries.sql lisatud, 5 päringut (AI abi JOIN-i süntaksi kontrolliks)
```

### Näide 2 — Dokumendi lõpus (tehnilise kirjelduse, README vm)

Lisa dokumendi lõppu lühike märkus:

```markdown
## AI kasutamine

Selle dokumendi koostamisel kasutasin ChatGPT-d inglise keele grammatika
kontrolliks README-s. Kõik tehnilised otsused ja süsteemi kirjeldus on 
minu oma. AI soovitusi kontrollisin võrreldes MySQL dokumentatsiooniga.
```

### Näide 3 — Taski kommentaaris (issue'l)

Kui sulged issue'd, lisa ka:

```markdown
Mis tegin: lõin ERD-i Mermaidiga, 4 tabelit, PK/FK seadistatud.

AI abi: küsisin Claudelt "Millised tabelid on minimaalselt vajalikud 
broneerimissüsteemile?" — sain vihjed, aga konkreetsed tabelid ja 
nende väljad kavandasin oma analüüsi põhjal ise.
```

### Näide 4 — Koodifailis kommentaarina

```bash
#!/bin/bash
# backup.sh — SportBase andmebaasi backup
# AI abi: ChatGPT aitas find käsu süntaksiga (-mtime parameeter)
# Testisin käsku tühjas kataloogis enne cron'i lisamist
```

---

## ⚠️ Reegel — mida AI EI TOHI teha sinu eest

Kui AI teeb **kogu** töö sinu eest, sa ei õpi midagi. Seega AI **ei tohi** kirjutada:

- **"Mõtle" vastused** — need on sinu projekti kohta, AI ei tea
- **Miks sa oma otsuse tegid** — ainult sina tead, miks valisid just need tabelid
- **Põhjendused** ("põhjenda, miks valisid selle riistvara")
- **Refleksioon** ("mis oli raske, mida õppisin")

Kui õpetaja küsib "miks sa selle valisid?" ja sa ei oska vastata — siis sa ei ole seda õppinud, olenemata sellest kas AI kirjutas koodi sinu eest.

---

## Kuidas AI-d kasutada — samm-sammult

1. **Proovi ise kõigepealt** — isegi kui ei tea, proovi. Vigadest õpid.
2. **Küsi konkreetselt** — mitte "tee mulle andmebaas" vaid "mis andmetüüp sobib telefoninumbri hoidmiseks MySQL-is?"
3. **Loe hoolega vastust** — ära kopeeri pimesi
4. **Kontrolli ALATI tulemust** — käivita serveris, vaata kas töötab
5. **Seleta enda sõnadega** — kui sa ei oska selgitada, sa ei ole õppinud
6. **Maini oma töös, mida AI tegi** — ausalt ja lühidalt

---

## Prompti näited tasemel

### Algaja tase — küsi selgitust
```
Mis vahe on CHAR ja VARCHAR andmetüüpidel MySQL-is? 
Millal kasutada kumba?
```

### Keskmine tase — küsi abi konkreetse probleemiga
```
Mul on tabel "treeningud" ja tabel "osalejad". 
Tahan teha päringut mis näitab iga treeningu kohta 
osalejate arvu. Kuidas JOIN ja GROUP BY kasutada?
```

### Kõrgem tase — küsi disainiabi
```
Kavanadan broneerimiskeskuse süsteemiarhitektuuri. 
Mis komponendid peavad olema et süsteem töötaks turvaliselt? 
Nimeta komponendid, ära kirjuta mulle dokumenti valmis.
```

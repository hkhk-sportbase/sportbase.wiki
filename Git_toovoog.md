# Git töövoog

Git = muudatuste ajalugu. GitHub = koht kus su repo elab. Classroom = igal õpilasel oma privaatne repo.

---

## Mõisted — kiire vaade

| Sõna | Mis see on |
|---|---|
| **Repo** | Projekti kaust + ajalugu |
| **Branch** | Paralleelne tööjoon (`paev1`, `paev2`...) |
| **Commit** | Muudatuse salvestus + sõnum |
| **Push** | Saada oma arvutist GitHubi |
| **PR** | Palve liita oma branch main'i |
| **Merge** | PR kinnitamine |
| **Main** | Põhibranch — valmis töö |

---

## Igapäevane töö

```mermaid
flowchart LR
    A["🌅 Hommik<br>uus branch<br>paevX"] --> B["☀️ Töö ajal<br>commit + push<br>IGA taski järel"]
    B --> C["🌆 Päeva lõpus<br>PR → merge"]
```

**Miinimum 5 committi päevas.** Kõik ühe päevaga? Maks "Täienda".

---

## Käsud

### Hommikul — uus branch

```bash
git checkout main
git pull
git checkout -b paev1
```

**GUI:** Main → Fetch → New branch → `paev1`

### Iga taski järel — commit + push

```bash
git add .
git commit -m "paev1-task1: spordibaasi analüüs"
git push origin paev1
```

**GUI:** Stage → Commit → Push

### Päeva lõpus — PR + merge

GitHub brauseris:
1. Kollane riba → **Compare & pull request**
2. Pealkiri: `Päev 1 — Analüüs`
3. **Create pull request** → **Merge** → **Confirm**

### Järgmisel päeval

```bash
git checkout main
git pull
git checkout -b paev2
```

---

## Commit sõnumid

**Hea:**
```
paev1-task1: analüüs, 6 spordiala
paev2-task1: linux server + tulemüür
paev2-task2: MySQL + 3 tabelit
```

**Halb:**
```
update
fix
task 1
valmis
```

Halb = õpetaja küsib "mis sa tegid?" — sa ei oska vastata.

---

## Kui midagi läheb valesti

```bash
git status           # mis seis?
git log --oneline -5 # viimased commitid

# Vales branchis?
git stash
git checkout oige-haru
git stash pop

# Unustasid push'ida?
git push origin paevX
```

**Midagi läks totaalselt katki → ÄRA KUSTUTA. Küsi õpetajalt.**

---

## Mida õpetaja näeb

- Mitu committi päevas (miinimum 5)
- Millal commitisid (päeva jooksul? või kõik viimasel tunnil?)
- Commit sõnumeid (kas on selge mida tegid?)
- PR-d (kas iga päev merge'itud main'i?)

**Kõik ühel päeval = maks "Täienda".**

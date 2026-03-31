# Git töövoog — SportBase projekt

## Mis on Git ja GitHub?

**Git** on versioonihalduse tööriist — see jälgib kõiki muudatusi mida sa oma failides teed. Kui midagi läheb katki, saad alati tagasi minna eelmise versiooni juurde.

**GitHub** on veebikeskkond kus sinu Git repod elavad. Seal näevad õpetajad sinu tööd ja saavad tagasisidet anda.

**GitHub Classroom** on GitHubi tööriist koolidele — õpetaja loob ülesande ja iga õpilane saab oma privaatse repo. Ainult sina ja õpetajad näevad sinu repot.

### Põhimõisted

- **Hoidla (repo/repository)** — kaust kus sinu projekti failid on. GitHubis on igal õpilasel oma hoidla.
- **Haru (branch)** — eraldi tööjoon kus sa töötad. Iga päev lood uue haru (paev1, paev2...). See hoiab sinu päevase töö eraldi kuni oled valmis selle main'i lisama.
- **Salvestus (commit)** — ühe muudatuse salvestamine. Nagu "Save" aga koos kirjeldusega mida tegid.
- **Üleslükkamine (push)** — commitide saatmine oma arvutist GitHubi. Enne push'i on töö ainult sinu arvutis.
- **Tõmbepalve (Pull Request / PR)** — palve oma haru muudatused main'i lisada. Õpetaja näeb PR-is kõiki sinu päeva commite.
- **Liitmine (merge)** — PR kinnitamine, sinu haru muudatused lähevad main'i.
- **Main** — peamine haru (branch). Siin on sinu lõplik, kinnitatud töö.

---

## Igapäevane rutiin

**See on OLULINE — ära jäta vahele! Kui kõik commitid on ühel päeval (nt reede õhtul), on maksimaalne tulemus "Täienda" olenemata kvaliteedist.**

| Millal | Mida teed |
|---|---|
| **Hommikul** | main → pull → loo uus haru (branch) paevX |
| **Töö ajal** | Commiti IGA taski järel + push |
| **Päeva lõpus** | Push → PR (paevX → main) → merge → refleksioon Discussions'isse |

---

## 1. Päeva alustamine — uus haru (branch)

### Terminalis

```bash
git checkout main
git pull
git checkout -b paev1
```

### GitHub Desktop / VSCode GUI-s

1. Vasakul ülanurgas: vali **main** haru (branch)
2. Vajuta **Fetch origin** (tõmbab uusimad failid)
3. Branch → **New branch** → nimi: `paev1`

Järgmistel päevadel: `paev2`, `paev3`, `paev4`, `paev5`.

---

## 2. Commitimine töö käigus

Commiti IGA TASKI JÄREL, mitte päeva lõpus korraga. Vähemalt 3–5 committi päevas.

### Commit sõnumi formaat

```
paevX-taskY: mida tegid
```

### Terminalis

```bash
git add paev1/task1_spordibaasi_analyys.md
git commit -m "paev1-task1: spordibaasi analüüs"
git push origin paev1
```

### GitHub Desktop GUI-s

1. Vasakul näed muudetud faile — tee linnukesed failidele mida commitid
2. All vasakul: kirjuta commit sõnum, nt `paev1-task1: spordibaasi analüüs`
3. Vajuta **Commit to paev1**
4. Ülaosas vajuta **Push origin**

### VSCode GUI-s

1. Vasakul Source Control ikoon (haru kujuline)
2. Muudetud failide kõrval vajuta **+** (stage)
3. Ülaosas kirjuta commit sõnum
4. Vajuta **✓ Commit**
5. Vajuta **Sync Changes** (= push)

### Hea vs halb commit sõnum

```
HEA:
paev1-task1: spordibaasi analüüs, 6 spordiala kirjeldatud
paev1-task2: ERD diagramm, 6 tabelit, kõik seosed määratud
paev2-task1: linux server seadistatud, tulemüür aktiivne

HALB:
update
fix
task 1
valmis
```

Halb commit sõnum = õpetaja küsib "mida sa tegid?" ja sa ei oska vastata.

---

## 3. Päeva lõpetamine — Pull Request ja merge

### Push (kui pole veel)

**Terminalis:**
```bash
git status
git push origin paev1
```

**GitHub Desktop:** vajuta **Push origin**

### PR tegemine GitHubis (brauseris)

1. Mine oma repo lehele GitHubis
2. Näed kollast riba: **"paev1 had recent pushes"** → vajuta **"Compare & pull request"**
3. Pealkiri: `Päev 1 — Analüüs ja planeerimine`
4. Kirjeldus: kopeeri oma refleksiooni kokkuvõte siia
5. Vajuta **"Create pull request"**

### PR merge'imine

1. PR lehel vajuta **"Merge pull request"**
2. Vajuta **"Confirm merge"**
3. Valmis — päeva töö on nüüd main harus

---

## 4. Järgmise päeva alustamine

### Terminalis

```bash
git checkout main
git pull
git checkout -b paev2
```

### GitHub Desktop GUI-s

1. Vali **main** haru (branch)
2. Vajuta **Fetch origin** → **Pull origin**
3. Branch → **New branch** → `paev2`

**NB:** Uue päeva haru saab luua AINULT kui eelmise päeva PR on merge'itud main'i. Kui pole — tee kõigepealt merge.

---

## Kokkuvõte

| Millal | Mida teed | Terminal | GUI |
|---|---|---|---|
| Hommikul | Loo päeva haru (branch) | `git checkout main && git pull && git checkout -b paevX` | Main → Fetch → New branch |
| Iga taski järel | Commiti ja push'i | `git add . && git commit -m "..." && git push origin paevX` | Stage → Commit → Push |
| Päeva lõpus | PR + merge | Push → GitHubis PR | Push → Create PR → Merge |
| Päeva lõpus | Refleksioon | — | Discussions → New → Reflektsioonid |

Miinimum commitid päeva kohta: 5 (3 taski + vaheetapid + refleksioon).

---

## Kui midagi läheb valesti

```bash
# Vaata mis seis on
git status
git log --oneline -5

# Kui unustasid push'ida
git push origin paevX

# Kui oled vales branchis
git stash
git checkout oige-haru
git stash pop

# Kui midagi läks totaalselt katki
# ÄRA KUSTUTA MIDAGI — küsi õpetajalt abi
```

---

## Kuidas õpetajad sinu tööd jälgivad

Õpetajad näevad GitHub Classroom kaudu (see on GitHubi tööriist mis näitab kõigi õpilaste reposi ühes kohas):
- Mitu committi päeva kohta (miinimum 5)
- Commit ajatemplid — kas töö on tehtud päeva jooksul või kõik korraga viimasel hetkel
- Commit sõnumid — kas on selge mida tegid
- PR-d — kas iga päev on merge'itud

**Kui kõik commitid on ühel päeval (nt reede õhtul): maksimaalne tulemus on "Täienda", olenemata kvaliteedist.**

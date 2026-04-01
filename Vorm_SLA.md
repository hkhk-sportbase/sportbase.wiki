# Kättesaadavus ja töökindlus

## Mis on SLA?

SLA (Service Level Agreement) — leping mis ütleb kui kindlalt süsteem töötab.

| SLA % | Lubatud maasaoleku aeg aastas |
|---|---|
| 99% | ~87 tundi |
| 99.9% | ~8.7 tundi |
| 99.99% | ~52 minutit |

**Probleem:** kirjutada "meie SLA on 99.9%" on lihtne. Tagada seda on raske.

---

## Kuidas päriselt tagada kõrge kättesaadavus?

Dokument ei hoia süsteemi üleval. Tehniline lahendus hoiab.

```mermaid
flowchart TD
    A["Tahan 99.9% kättesaadavust"] --> B{"Kuidas?"}
    B --> C["❌ Kirjutan dokumenti\n'meie SLA on 99.9%'\n→ süsteem ikka kukub"]
    B --> D["✅ Ehitan HA lahenduse\n2 serverit + keepalived\n→ slave võtab üle automaatselt"]
```

---

## ⭐ Valikuline lisaülesanne — ehita päriselt

Asemel et arvutada SLA protsenti — **ehita töötav HA lahendus**:

- 2 serverit (master + slave)
- Keepalived — automaatne ülevõtmine
- VIP — kasutaja ei märka serverite vahetust
- MySQL replikatsioon — andmed on mõlemas serveris

**Tulemus:** sinu süsteem talub serveri rikke ilma et kasutajad midagi märkaksid.

👉 Juhend: [Kõrge kättesaadavus (HA)](Juhend_HA)

---

## Põhiülesanne — dokumenteeri oma süsteemi riskid

Kirjuta `paev3/task2_sla.md`:

### Riskid

| Risk | Tõenäosus | Mõju | Lahendus |
|---|---|---|---|
| *(nt server kukub)* | *(kõrge/keskmine/madal)* | *(kirjelda)* | *(mis teeksid?)* |

### Küsimused millele vasta

- Mis on sinu süsteemi **single point of failure**?
- Kui server kukub kell 14:00 — mis juhtub? Kes märkab? Kui kaua taastamine võtab?
- Mis on **RTO** (Recovery Time Objective) — kui kiiresti pead süsteemi taastama?
- Mis on **RPO** (Recovery Point Objective) — kui vana backup on aktsepteeritav?

## Allikad

- [Kõrge kättesaadavuse juhend](Juhend_HA) — kuidas ehitada päriselt
- [uptime.is](https://uptime.is/) — SLA kalkulaator
- [Sõnastik](Sonastik) — SLA, RTO, RPO, downtime selgitused

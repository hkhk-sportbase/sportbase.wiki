# Töökindluse vorm

> [!NOTE]
> Loe esmalt: [Kõrge kättesaadavuse juhend](Juhend_HA) — mis on HA, miks vaja, näide

---

## Täida ise — `paev3/task2_sla.md`

### 1. Süsteemi riskid

| Risk | Tõenäosus | Mõju | Lahendus |
|---|---|---|---|
| | kõrge / keskmine / madal | | |
| | | | |
| | | | |

### 2. Single point of failure

- Mis on sinu süsteemis see üks koht mis kõik maha võtab kui katki läheb?
- Kuidas oled selle lahendanud arhitektuuriskeemil?

### 3. Hooldus

- Kuidas saad serveri hoolduseks maha võtta ilma et kasutajad märkaksid?
- Mis järjekorras teed? (samm-sammult)

### 4. Taastamine

- **RTO** — kui kiiresti peab süsteem taas tööle saama?
- **RPO** — kui vana andmete kadu on aktsepteeritav?

### 5. HA arhitektuur

- Kas sinu arhitektuuriskeemil on 2 serverit, VIP ja keepalived märgitud?
- Kirjelda lühidalt kuidas failover toimub (master kukub → mis juhtub?)

---

## Allikad

- [Juhend_HA](Juhend_HA) — selgitus + näide + konfig allikad
- [uptime.is](https://uptime.is/) — SLA kalkulaator
- [Sõnastik](Sonastik) — RTO, RPO, SLA, downtime

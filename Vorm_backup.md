# Backup plaani vorm

> [!NOTE]
> Loe esmalt: [Sõnastik](https://github.com/hkhk-sportbase/sportbase/wiki/Sonastik) — mis on RTO, RPO, backup tüübid

Kaks osa: (A) praktiline backup skript mille sa päriselt teed, (B) backup strateegia dokumendina.

---

## Näide — Lillede poe backup strateegia

> [!WARNING]
> Lillede poe näide — et näidata KUIDAS mõelda. Spordibaasi strateegia kavandad ise!

**Küsimus:** Millal teha backup? Kui kaua säilitada? Kuidas testida?

Florist mõtles: meie pood on lahti E–L kell 09–18. Öine aeg on vaba. Andmed on väikesed (~400 KB). Kaotada ei tohi tellimusi — kui tellimus kaob, klient ei saa oma pulmalilled kätte.

| Parameeter | Väärtus | Põhjendus |
|---|---|---|
| Backup tüüp | Full (mysqldump) | Andmemaht väike, full on lihtsaim ja usaldusväärseim |
| Sagedus | Iga öö | Päeva tellimused salvestatakse igal ööl |
| Kellaaeg | 03:00 | Pood kinni, server vaba, kliendid ei ühenda |
| Hoiukoht | Eraldi arvuti + pilv (Google Drive) | Kui peamine server põleb maha, on pilves koopia |
| Säilitusaeg | 30 päeva | Viga võib avastada alles nädal hiljem |
| RTO | 4 tundi | Käsitsi taastamine, florist pole IT-spets |
| RPO | 24 tundi | Kaotame kuni ühe päeva tellimused — aktsepteeritav |
| Kes vastutab | Admin (florist ise) | Väike firma, eraldi IT-admini pole |
| Kuidas testitakse | Kord kvartalis: taasta backup → vaata kas tellimused on sees | Testimata backup = ei usalda backupi |

*Florist küsis endalt: mis on halvim stsenaarium? Vastus: pulmalilled unustatud, pulm rikutud. Seega RPO = 1 päev on piir.*

---

## A. Praktiline — mysqldump + cron

### Backup skript

```bash
#!/bin/bash
# backup.sh — [SINU süsteemi] andmebaasi backup
DATUM=$(date +%Y%m%d_%H%M%S)
mysqldump -u [kasutaja] -p[parool] [andmebaasi_nimi] > /home/backup/db_$DATUM.sql
# Kustuta vanemad kui [X] päeva
find /home/backup -name "*.sql" -mtime +[X] -delete
```

Asenda `[kandmed]` oma süsteemi andmetega. Aeg ja sagedus peavad vastama sinu RPO-le.

### Cron seadistus

```
# crontab -e
[minut] [tund] * * * /home/backup/backup.sh
```

Kasuta [crontab.guru](https://crontab.guru/) et leida õige cron süntaks.

### Taastamise test

```bash
# Loo test-andmebaas
mysql -u root -p -e "CREATE DATABASE test_restore;"
# Taasta backup
mysql -u root -p test_restore < /home/backup/db_[kuupäev].sql
# Kontrolli — vali üks tabel ja loe read
mysql -u root -p test_restore -e "SELECT COUNT(*) FROM [tabel];"
# Kustuta test
mysql -u root -p -e "DROP DATABASE test_restore;"
```

---

## B. Sinu backup strateegia — täida ise

> [!IMPORTANT]
> Kellaaeg, sagedus ja hoiukoht sõltuvad SINU kasutajatest ja riskidest. Mõtle läbi: millal on server kõige vähem koormatud? Mis on halvim stsenaarium, kui andmed kaovad?

| Parameeter | Väärtus | Põhjendus |
|---|---|---|
| Backup tüüp | | (full / incremental / differential) |
| Sagedus | | |
| Kellaaeg | | Miks just see aeg? |
| Hoiukoht | | |
| Säilitusaeg | | |
| Taastamise aeg (RTO) | | |
| Andmekao piir (RPO) | | |
| Kes vastutab | | |
| Kuidas testitakse | | |

---

## Mõtle

- Millal on server KÕIGE vähem kasutuses? → backup peaks käima siis
- Mis on halvim stsenaarium kui andmed kaovad? → see määrab sinu RPO
- Kas sa oled backup PÄRISELT taastanud ja kontrollinud? (kirjeldus ilma testimiseta ei loe)

## Allikad

- [mysqldump dokumentatsioon](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)
- [crontab.guru](https://crontab.guru/) — cron süntaksi kontrollija
- [Sõnastik](https://github.com/hkhk-sportbase/sportbase/wiki/Sonastik) — RTO, RPO, backup tüübid
- AI prompt: "Selgita mis vahe on full, incremental ja differential backupil. Millal kumba kasutada?"

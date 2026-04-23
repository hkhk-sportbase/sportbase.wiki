# Linux ja BSD

> [!TIP]
> **Kust alustada — kui tundub keeruline:**
> 1. Vali **üks** OS (kui ei tea, vali Ubuntu — sellest on kõige rohkem juhendeid)
> 2. Mine **järjekorras** läbi: Proxmoxi ligipääs → OSi paigaldus → võrguseaded → turvalisus
> 3. Korraga **üks samm** — tee valmis, siis järgmine
> 4. Jäid kinni? → küsi kaaslaselt või loo `abi` label'iga issue

---

## Põhijuhendid — läbi järjekorras

1. [Kooli Proxmoxi ligipääs](https://docs.google.com/document/d/1RwVsNdoz6f0l8DNLB_5yqDDgnFO35JfY/edit?usp=sharing)
2. Linuxi serveri paigaldus — vali **üks**:
   - [AlmaLinux](https://docs.google.com/document/d/17_Ilz9KAMoqU7VPJXAerU7YkOy5T8zxS5Y-bqdM-1UQ/edit?usp=sharing)
   - [Debian](https://docs.google.com/document/d/1t3dqkUdo2Av2lsR4F0UoFaPJhnhfpLmUl26JYcrqqI8/edit?usp=sharing)
   - [Ubuntu](https://docs.google.com/document/d/1VSzLpuNlpixw-Fz4u0ZnadSodZb1_y9i7m4xFrudIDI/edit?usp=sharing)
3. [Linuxi võrguseaded](https://docs.google.com/document/d/1dBTEYgfGS1ofmxb14YhvFrpIxn4zFTkw1HxO1iHUPEM/edit?usp=sharing)
4. [DigitalOcean — Recommended Security Measures](https://www.digitalocean.com/community/tutorials/recommended-security-measures-to-protect-your-servers)

---

## Lisaallikad — kasuta kui põhijuhend ei piisa

### SSH võtmed

- [DigitalOcean — How to Configure SSH Key-Based Authentication](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server)
- [Red Hat — Using ssh-keygen and sharing for key-based authentication](https://www.redhat.com/en/blog/configure-ssh-keygen)

### Tulemüür

**UFW** (Debian, Ubuntu):
- [DigitalOcean — How To Set Up a Firewall with UFW](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu)
- [Ubuntu wiki — UFW](https://help.ubuntu.com/community/UFW)

**firewalld** (AlmaLinux):
- [AlmaLinux Wiki — Firewalld Beginner's Guide](https://wiki.almalinux.org/series/system/SystemSeriesA02)
- [LinuxBabe — Firewalld on RHEL/Alma/Rocky](https://www.linuxbabe.com/centos/firewalld-rhel-rocky-linux-alma-linux)

### Fail2ban

- [DigitalOcean — How to Protect SSH with Fail2ban](https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-ubuntu-20-04)
- [Linode — How to Use Fail2ban to Secure Your Server](https://www.linode.com/docs/guides/using-fail2ban-to-secure-your-server-a-tutorial/)

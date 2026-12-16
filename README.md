<h1 align="center">Štěpán Ptáček</h1>

<p align="center">
  <b>Defensive web security</b><br>
  Secondary-school student and independent web developer from the Czech Republic.<br>
  I harden the sites I build and write tools that check them.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-defensive_web_security-16a34a?style=for-the-badge">
  <img src="https://img.shields.io/badge/Edge-Cloudflare_Workers-f38020?style=for-the-badge">
  <img src="https://img.shields.io/badge/Czech_National-Cybersecurity_Competition-1f6feb?style=for-the-badge">
</p>

---

### 🔐 CYBER-SENTINEL — passive web security scanner

A free, **passive, opt-in** scanner that shows what a website exposes to the public — and how to fix it.

- **Security headers & cookies** (CSP, HSTS, X-Frame-Options, SameSite, …)
- **TLS versions and the certificate**, weak-cipher checks
- **Email & DNS hygiene** — SPF, DMARC, DKIM, CAA
- **Subdomains** from Certificate Transparency logs
- **Known vulnerabilities** of detected libraries and WordPress plugins (OSV.dev, FIRST EPSS, CISA KEV)
- **Secrets** accidentally left in public JavaScript
- **Open ports** read from Shodan's public InternetDB — never scanned actively

It uses only publicly available information. It **doesn't scan ports itself, doesn't probe hidden paths, respects `robots.txt`, and masks personal data.** Every finding comes with severity, impact and a concrete fix, exported as a written report.

**[Live ▶](https://limitlessweb.works/recon/)** · [showcase repo](https://github.com/Ptacik-CZ/cyber-sentinel)

---

### 🏆 Czech National Cybersecurity Competition (2026)

11th year, organised by the Centre for Cybersecurity.

- **Round 1** — full score **54/54**, **5th** in the Hradec Králové region (secondary-school category, 250+ competitors)
- **Round 2** — full score **80/80**, **18th of 538** nationwide

[Confirmed by my school ▶](https://www.gymnachod.cz/aktuality/kybersoutez-uspech-v-prvnim-i-druhem-kole/)

---

### 🛡️ How I harden my own sites

- Strict **Content-Security-Policy** with hashed inline scripts, no `unsafe-inline`
- **HSTS**, secure cookies, modern TLS only
- **`security.txt`** per [RFC 9116](https://limitlessweb.works/.well-known/security.txt)
- **A+** on [Mozilla HTTP Observatory](https://developer.mozilla.org/en-US/observatory/analyze?host=limitlessweb.works)

### 🧰 Working with

`HTTP security headers` · `TLS` · `SPF / DMARC / DKIM / CAA` · `Certificate Transparency` · `known-CVE triage` · `OWASP Top 10` · `Cloudflare Pages & Workers` · `TypeScript` · `Python`

### 📫 Contact

**[limitlessweb.works](https://limitlessweb.works)** · security contact in [security.txt](https://limitlessweb.works/.well-known/security.txt)

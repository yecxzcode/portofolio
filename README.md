<p align="center">
  <img src="./assets/glitch-banner.svg" alt="YECXZCODE — Cyber Brutalism Portfolio Banner" width="100%" />
</p>

<p align="center">
  <code>IDENTITY: YECXZCODE</code> · <code>CODENAME: KADN RED</code> · <code>ENV: ANDROID / TERMUX / DEBIAN PROOT</code> · <code>STATUS: ACTIVE</code>
</p>

<p align="center">
  <a href="#01--about--identity">About</a> ·
  <a href="#02--development-setup--workflow">Setup</a> ·
  <a href="#03--technical-stack--focus">Stack</a> ·
  <a href="#04--featured-builds--experiments">Builds</a> ·
  <a href="#05--security-research--learning-log">Security Log</a> ·
  <a href="#06--design-philosophy--repo-notes">Notes</a>
</p>

---

## 01 // About & Identity

Halo, saya **YECXZCODE** — *independent developer*, *mobile-first builder*, dan *technology explorer* yang terbiasa merakit perangkat lunak, skrip otomasi, serta eksperimen sistem langsung dari lingkungan mobile maupun Linux.

Pendekatan saya berangkat dari rasa ingin tahu teknis: membongkar cara kerja aplikasi dari lapisan bawah, menguji hipotesis secara iteratif, lalu mengubahnya menjadi utilitas yang benar-benar berjalan. Saya tidak menganggap proses *debugging*, log error, atau kegagalan *build* sebagai hambatan, melainkan bagian paling informatif dari rekayasa perangkat lunak.

Di repositori `portofolio` ini, fokus utamanya adalah mendokumentasikan arah kerja saya:
* **Rekayasa aplikasi mobile & web** dengan antarmuka yang fungsional serta eksperimen visual **Neo-Brutalism** dan **cyber-brutalism**.
* **Otomasi & layanan lokal** berbasis Node.js yang berjalan stabil di lingkungan terbatas.
* **Eksplorasi keamanan siber, jaringan, dan OSINT** secara bertahap di laboratorium atau ruang uji terkontrol.

---

## 02 // Development Setup & Workflow

Sebagian besar eksperimen dan *build* saya kerjakan dengan alur **mobile-first** (termasuk di perangkat seperti **Realme P3 Lite**), memadukan utilitas terminal dengan editor ringan:

```text
[Android / Termux]
  ├── proot-distro (Debian) ──▶ CLI tooling, riset paket, skrip otomasi
  ├── Node.js Runtime       ──▶ bot, webhook/handler lokal, utilitas media
  ├── CodeOnTheGo / IDE     ──▶ pengembangan Kotlin & iterasi UI mobile
  └── Git / GitHub          ──▶ versioning, dokumentasi, arsip portofolio

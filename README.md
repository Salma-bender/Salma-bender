<!-- ═══════════════ HEADER ═══════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0b3d2e,100:00ff9c&height=200&section=header&text=Salma%20Bender&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=Ing%C3%A9nieure%20S%C3%A9curit%C3%A9%20IT%20%C2%B7%20Blue%20Team%20%C2%B7%20SOC%20%C2%B7%20IA%20pour%20la%20d%C3%A9tection&descSize=17&descAlignY=58&animation=fadeIn" alt="Salma Bender" width="100%"/>
</p>

<p align="center">
  <a href="https://salma-bender.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=900&color=00FF9C&center=true&vCenter=true&width=640&lines=%24+whoami+%E2%86%92+SOC+Analyst+%7C+Blue+Team;D%C3%A9tection+%C2%B7+SIEM+%C2%B7+Threat+Intelligence+%C2%B7+SOAR;WAF+%2B+XDR+%2B+Machine+Learning+contre+l'%C3%A9vasion;CompTIA+Security%2B+certifi%C3%A9e+%E2%9C%94;%F0%9F%8E%AF+Stage+PFE+6+mois+%E2%80%94+f%C3%A9vrier+2027" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://salma-bender.github.io"><img src="https://img.shields.io/badge/Portfolio-salma--bender.github.io-0b8f5a?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/salma-bender-1b3842321"><img src="https://img.shields.io/badge/LinkedIn-Salma%20Bender-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:salmabenderpro@gmail.com"><img src="https://img.shields.io/badge/Email-Me%20contacter-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CompTIA-Security%2B%20SY0--701-C8202F?style=flat-square" alt="Security+"/>
  <img src="https://img.shields.io/badge/MACC%202026-%2362%20%2F%201068-gold?style=flat-square&logo=hackthebox&logoColor=black" alt="MACC 2026"/>
  <img src="https://img.shields.io/badge/TryHackMe-SOC%20L1%20%C2%B7%20AI%20Security-212C42?style=flat-square&logo=tryhackme&logoColor=white" alt="TryHackMe"/>
  <img src="https://img.shields.io/badge/Disponible-Stage%20PFE%20%C2%B7%20F%C3%A9vrier%202027-0b8f5a?style=flat-square&logo=checkmarx&logoColor=white" alt="Disponible : stage PFE février 2027"/>
</p>

---

## 👩‍💻 À propos

```yaml
nom:          Salma Bender
formation:    Ingénieur Sécurité IT, 5ᵉ année · FST Marrakech (UCA)
spécialité:   Blue Team · SOC / SIEM · CTI · SOAR · IA pour la détection
expérience:
  - PFA SOC — Al Barid Bank, DRSSI Rabat (2026)
  - Stage SOC — Groupe OCP, Khouribga (2025)
certifiée:    CompTIA Security+ (SY0-701)
recherche:    Stage PFE de 6 mois à partir de février 2027 — partout au Maroc
devise:       "Simuler l'attaque pour mieux construire la défense."
```

---

## 🚀 Projets phares

<table>
<tr>
<td width="50%" valign="top">

### 🧠 [WAF + XDR + IA contre l'évasion](https://github.com/Salma-bender/waf-xdr-ai-evasion)
![Statut](https://img.shields.io/badge/9%2F9%20phases-termin%C3%A9-00ff9c?style=flat-square)
![Python](https://img.shields.io/badge/Python-ML-3776AB?style=flat-square&logo=python&logoColor=white)

Le WAF bloque l'attaque connue, **l'IA rattrape l'évasion**, un **LLM génère la règle ModSecurity**, l'analyste la valide depuis le dashboard, et elle est appliquée automatiquement sur le WAF.

- 🔒 Lab pfSense **6 zones Zero Trust** (default deny)
- 📊 Dataset de **17 600 requêtes** labellisées (SQLi, XSS, LFI/RFI, RCE)
- 🌲 Random Forest binaire + famille, cycle de vie **OWASP ML Top 10**
- 🖥️ Service d'analyse continue intégré à **Wazuh** + dashboard SOC Flask
- 🤖 Pipeline **LLM → règle WAF** avec validation humaine

`ModSecurity` `OWASP CRS` `Wazuh` `scikit-learn` `Flask` `LLM`

</td>
<td width="50%" valign="top">

### 🛰️ [Plateforme SOC : SIEM + CTI + SOAR](https://github.com/Salma-bender/soc-platform-siem-cti-soar)
![PFA](https://img.shields.io/badge/PFA-Al%20Barid%20Bank-0b3d2e?style=flat-square)
![MTTR](https://img.shields.io/badge/MTTR-49%20s-00ff9c?style=flat-square)

Wazuh, MISP, TheHive + Cortex + Shuffle sous Docker, **7 règles mappées MITRE ATT&CK**.

- ⚡ Réponse automatisée en **49 s** : alerte Wazuh → corrélation MISP → blocage IP pfSense → cas TheHive → e-mail
- 🧱 Validée en WAN et sur **LAN micro-segmenté**
- 🎯 Kill chain AD détectée de bout en bout : GoPhish → Sliver C2 → persistance → Kerberoasting

`Wazuh` `MISP` `TheHive` `Shuffle` `pfSense` `MITRE ATT&CK`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ [Audit & durcissement CIS](https://github.com/Salma-bender/audit-durcissement-cis-windows11-fortigate)
Audit Windows 11 et FortiGate selon les CIS Benchmarks, la DNSSI et la loi 05-20, durcissement scripté en PowerShell.

- Windows 11 : **25 % → 85 %**
- FortiGate : **8,9 % → 80,4 %**

`PowerShell` `FortiGate` `CIS` `Hydra`

</td>
<td width="50%" valign="top">

### 🔐 [Architecture d'entreprise sécurisée](https://github.com/Salma-bender/pfsense-openvpn-suricata-lab)
Réseau segmenté, VPN client-to-site avec PKI interne, durcissement Ubuntu et **IPS Suricata inline**, validé par scans, brute force et flood.

`pfSense` `OpenVPN` `PKI` `Suricata`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🕵️ [Attaque & détection d'intrusions](https://github.com/Salma-bender/Simulation-d-attaque-et-detection-d-intrusions)
Stage Groupe OCP : exploitation vsftpd 2.3.4 (CVE-2011-2523) via Metasploit, analyse Suricata et Zeek pour identifier les IoC.

`Metasploit` `Security Onion` `Zeek`

</td>
<td width="50%" valign="top">

### 🌐 [Backbone MPLS multi-sites](https://github.com/Salma-bender/mpls-backbone-ospf-ldp-mpbgp)
6 routeurs PE/P reliant 3 sites : OSPF, LDP, MP-BGP VPNv4, avec étude IPsec, QoS et Fast Reroute.

`MPLS` `OSPF` `MP-BGP` `VPN L3`

</td>
</tr>
</table>

---

## 🧰 Arsenal technique

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,kali,ubuntu,docker,python,bash,powershell,flask,sqlite,git,github,vscode&perline=12" alt="Skills"/>
</p>

| Domaine | Outils |
|:--|:--|
| 🛰️ **SOC & SIEM** | Wazuh · Sysmon · MITRE ATT&CK · Triage d'alertes · Analyse de logs |
| 🧠 **Threat Intel & SOAR** | MISP · TheHive · Cortex · Shuffle · IOCs · Playbooks |
| 🛡️ **Défense & réseaux** | ModSecurity / OWASP CRS · XDR · Suricata · Security Onion · pfSense · OpenVPN · IPsec · Active Directory |
| ⚔️ **Offensif** | Kali · Metasploit · Burp Suite · Nmap · Sliver C2 · GoPhish · Impacket · Hashcat · Évasion WAF |
| 🤖 **IA & sécurité** | scikit-learn · pandas · Random Forest · Classification de payloads · Règles générées par LLM |
| 📜 **Gouvernance** | Loi 05-20 · DNSSI · CIS Benchmarks · ISO 27001 (notions) |

---

## 🏆 Certifications & compétitions

<table>
<tr>
<td valign="top" width="50%">

**📜 Certifications**
- ✅ **CompTIA Security+ (SY0-701)** — [vérifier](https://cp.certmetrics.com/comptia/en/public/verify/credential/4ee83299bb44400aa6463486d4b4dee9)
- ✅ TryHackMe — SOC Level 1 · Cybersecurity 101 · AI Security
- ✅ Cisco — Introduction à la Cybersécurité · Ethical Hacker

</td>
<td valign="top" width="50%">

**🏁 CTF**
- 🥇 **MACC 2026** (DGSSI & SecDojo) — **1ʳᵉ FST Marrakech**, 62ᵉ / 1068 équipes
- 🏴 **ST4F1T CTF** (ENSA Marrakech, 2025) — 16ᵉ place

</td>
</tr>
</table>

---

## 🔭 En ce moment

```diff
+ ✔ Projet WAF + XDR + IA terminé : 9/9 phases, jusqu'au pipeline LLM → règle WAF
+ ✔ CompTIA Security+ obtenue · TryHackMe AI Security complétée
! ➜ Je cherche mon stage PFE de 6 mois (février 2027) en SOC, détection ou sécurité défensive
```

---

## 📈 Activité GitHub

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Salma-bender&background=0d1117&border=0b3d2e&ring=00ff9c&fire=00ff9c&currStreakLabel=00ff9c&sideLabels=ffffff&currStreakNum=ffffff&sideNums=ffffff&dates=8b949e&stroke=0b3d2e&hide_border=false&border_radius=10&locale=fr" alt="GitHub streak"/>
</p>

---

<p align="center">
  <b>Un projet SOC, de détection ou de durcissement ? Envie d'échanger sur la sécurité ?</b><br/>
  <a href="https://www.linkedin.com/in/salma-bender-1b3842321">LinkedIn</a> · <a href="mailto:salmabenderpro@gmail.com">E-mail</a> · <a href="https://salma-bender.github.io">Portfolio</a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff9c,50:0b3d2e,100:0d1117&height=110&section=footer" width="100%" alt="footer"/>
</p>

<!-- ═══════════════════════════  HEADER  ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:003b46,100:00ff9c&height=220&section=header&text=Thiago%20Freire&fontSize=60&fontColor=00ff9c&fontAlignY=38&desc=Defensive%20Security%20%E2%80%A2%20SOC%20%E2%80%A2%20Blue%20Team&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="header"/>
</p>

<p align="center">
  <a href="https://github.com/thigontp">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=00FF9C&center=true&vCenter=true&width=640&lines=%3E+Hi%2C+I'm+Thiago+%F0%9F%91%8B;%3E+Cybersecurity+student+%7C+SOC+%2F+Blue+Team;%3E+Triaging+alerts.+Hunting+false+positives.;%3E+Learning+in+public+%F0%9F%9B%A1%EF%B8%8F" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/thiago-freire-ti/"><img src="https://img.shields.io/badge/LinkedIn-Thiago%20Freire-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://www.instagram.com/thigo__f/"><img src="https://img.shields.io/badge/Instagram-%40thigo__f-E4405F?style=for-the-badge&logo=instagram&logoColor=white"/></a>
  <a href="https://github.com/thigontp"><img src="https://img.shields.io/badge/GitHub-%40thigontp-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=thigontp&style=for-the-badge&color=00ff9c&label=PROFILE+VIEWS" alt="profile views"/>
</p>

---

## `$ whoami`

```bash
┌──(thiago㉿soc-lab)-[~]
└─$ cat profile.yml
```

```yaml
name:      Thiago Freire
age:       33
role:      Cybersecurity Student
focus:     [Defensive Security, SOC, Blue Team, Incident Response]
education: Information Systems @ Centro Universitário Impacta (2026–2028)
mindset:   "learn by doing → CTFs, labs and real projects"
status:    🟢 online | building a SOC incident-response agent
```

---

## 🎯 `focus.map()`

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ SOC / Incident Response
- SIEM alert triage
- False-positive / false-negative analysis
- Playbooks & final incident reports

### 🔵 Blue Team
- Detection & containment
- DLP / Zero Trust
- Prevention: patching, phishing-resistant MFA, segmentation

</td>
<td width="50%" valign="top">

### 🚩 CTF Practice
- picoCTF · TryHackMe · HackTheBox
- With the **CYBERDIMENSION** learning community

### ⚖️ Governance
- LGPD
- GRC discussions

</td>
</tr>
</table>

---

## 🛠️ `stack --learning`

<p align="center">
  <img src="https://img.shields.io/badge/Elastic%20Security-SIEM-005571?style=for-the-badge&logo=elastic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Zabbix%208.0%20LTS-Monitoring-D40000?style=for-the-badge&logo=zabbix&logoColor=white"/>
  <img src="https://img.shields.io/badge/Grafana%2013.3.2-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cisco%20Packet%20Tracer-Networking-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Labs-212C42?style=for-the-badge&logo=tryhackme&logoColor=white"/>
  <img src="https://img.shields.io/badge/HackTheBox-Labs-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black"/>
  <img src="https://img.shields.io/badge/picoCTF-CTF-0A0A0A?style=for-the-badge&logo=hackaday&logoColor=00ff9c"/>
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-Framework-C8102E?style=for-the-badge"/>
</p>

| Tool | Purpose |
|:--|:--|
| **Elastic Security** (self-managed, Basic) | My learning SIEM |
| **Zabbix 8.0 LTS** | Monitoring & alert correlation |
| **Grafana 13.3.2** | SOC dashboards |
| **Cisco Packet Tracer** | Networking labs — Cisco Networking Academy: *Networking Fundamentals*, *Cybersecurity Fundamentals*, *AI in the Modern World* |

---

## 🔐 `project: soc-ir-agent` <sub>(learning)</sub>

> An incident-response agent that **triages SIEM alerts**, maps possible problems, checks **false positives/negatives**, fills **playbooks** and produces a **final report**.

```mermaid
flowchart LR
    A[🚨 SIEM Alert] --> B[🔎 Triage]
    B --> C[🌐 Threat Intel<br/>enrichment]
    C --> D{FP / FN<br/>check}
    D -->|true positive| E[📋 Playbook]
    D -->|false positive| F[✅ Justify & close]
    E --> G{Critical<br/>block?}
    G -->|yes| H[👤 Human approval]
    G -->|no| I[📝 Final report]
    H --> I
```

**Guardrails**
- 👤 Human approval required for critical blocks
- 🕶️ Sensitive data masking — CPF, passwords, tokens

**Threat intel sources**

<p>
  <img src="https://img.shields.io/badge/NVD-NIST-1F4E79?style=flat-square"/>
  <img src="https://img.shields.io/badge/CISA-KEV-003366?style=flat-square"/>
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-C8102E?style=flat-square"/>
  <img src="https://img.shields.io/badge/AbuseIPDB-IP%20Reputation-5C2D91?style=flat-square"/>
  <img src="https://img.shields.io/badge/VirusTotal-File%2FURL-394EFF?style=flat-square&logo=virustotal&logoColor=white"/>
</p>

**Test battery**

```text
[██████░░░░░░░░░░░░░░░]  6 / 21 cases approved  (28.6%)

 ✔ Phishing
 ✔ Brute force
 ✔ Credential dumping
 ✔ Beaconing
 ✔ KEV CVE exploitation
 ✔ Justified backup false positive
 ◌ 15 more in progress...
```

---

## 📚 `cat background.log`

```diff
+ [2026–2028] Centro Universitário Impacta — Information Systems / Cybersecurity and Networks
+ [work]      Porto — professional experience (Alphaville)
+ [event]     Febraban GoHacking — participant
+ [community] CYBERDIMENSION — cybersecurity learning community
```

---

## 📊 `stats --github`

<p align="center">
  <img width="100%" src="./profile-summary-card-output/github_dark/0-profile-details.svg" alt="Profile details"/>
</p>

<p align="center">
  <img height="180" src="./profile-summary-card-output/github_dark/3-stats.svg" alt="GitHub stats"/>
  <img height="180" src="./profile-summary-card-output/github_dark/1-repos-per-language.svg" alt="Repos per language"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=thigontp&theme=dark&background=0d1117&ring=00ff9c&fire=00ff9c&currStreakLabel=00ff9c&hide_border=true" alt="GitHub streak"/>
</p>

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=4000&pause=1000&color=00FF9C&center=true&vCenter=true&width=600&lines=Learning+in+public.;Starting+in+Blue+Team+%2F+SOC%3F+Let's+connect!" alt="footer typing"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/thiago-freire-ti/">
    <img src="https://img.shields.io/badge/Let's%20connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff9c,50:003b46,100:0d1117&height=120&section=footer" width="100%" alt="footer"/>
</p>

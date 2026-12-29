<img src="./assets/abdullah.svg" width="100%" alt="Abdullah Ahsan (HACKffee) · Detection engineering and Android security">

<p align="center">
  <img src="./assets/intro.svg" width="640" alt="Hey, I’m Abdullah. Call me HACKffee. I trace packets, investigate alerts, and build Android analysis tools.">
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=CRAzyAbd&amp;label=PROFILE+VIEWS&amp;style=for-the-badge&amp;color=087459" alt="Profile views">
  <img src="./assets/badges/microsoft-sc-900.svg" alt="Microsoft SC-900 · 920/1000">
  <img src="./assets/badges/past-year-milestone.svg" alt="Past-year milestone · 337 contributions">
</p>

I’m **Abdullah Ahsan**, a B.Tech computer science student at **VIT Bhopal University** specializing in **Cybersecurity and Digital Forensics**. I build tools that let me follow an alert back to the web request, network flow, or Linux process that triggered it.

## 🛡️ Featured projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/CRAzyAbd/nightwatch">NIGHTWATCH</a></h3>
<p><b>Web application firewall</b><br><code>Python · Flask · Docker</code></p>
<p>I built a reverse proxy that puts rule matches, IP reputation, and model scores next to each request. Its dashboard lets me trace a verdict back to the traffic that triggered it.</p>
<a href="https://github.com/CRAzyAbd/nightwatch/blob/c37c739e121ae42d2a8dd4ac780b604bfc9e6f13/screenshots/10-ml-review.png">Inspect the dashboard →</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/CRAzyAbd/nids-ml">NIDS-ML</a></h3>
<p><b>Network intrusion detection</b><br><code>Scapy · scikit-learn · Flask</code></p>
<p>I turn packets into 36 features per network flow. A Random Forest classifies traffic patterns while an Isolation Forest surfaces unusual flows in a live dashboard.</p>
<a href="https://github.com/CRAzyAbd/nids-ml/blob/main/assets/screenshots/dashboard-alerts.png">See a network alert →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/CRAzyAbd/keylogger-detector">Keylogger Detector</a></h3>
<p><b>Linux endpoint monitoring</b><br><code>Python · Linux · Node.js</code></p>
<p>I built a monitor that correlates keyboard-device access with periodic outbound connections. Each alert identifies the process and the behaviors behind its score.</p>
<a href="https://github.com/CRAzyAbd/keylogger-detector/blob/main/detector/scoring.py">Read the scoring logic →</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/CRAzyAbd/glasscage">GlassCage</a></h3>
<p><b>Android malware analysis</b><br><code>Androguard · Frida · mitmproxy</code></p>
<p>I’m building an Android sandbox to compare what an app requests with what it does at runtime. My prototypes inspect permissions, trace screen changes, and record outbound HTTP requests.</p>
<a href="https://github.com/CRAzyAbd/glasscage">Explore the prototypes →</a>
</td>
</tr>
</table>

<details>
<summary>View the NIGHTWATCH traffic dashboard</summary>

![NIGHTWATCH traffic dashboard showing per-request verdicts and model review](https://raw.githubusercontent.com/CRAzyAbd/nightwatch/c37c739e121ae42d2a8dd4ac780b604bfc9e6f13/screenshots/10-ml-review.png)

</details>

Outside security, I built [RetailPulse](https://github.com/CRAzyAbd/RetailPulse) to reconcile PostgreSQL reports against retail transactions and [SoloSystem](https://github.com/CRAzyAbd/SoloSystem) to turn my daily routines into quests in an offline Android app.

## ⚡ My security toolkit

### Network, endpoint, and Android analysis

<p align="center">
  <img src="./assets/badges/packets.svg" alt="Packets · Scapy">
  <img src="./assets/badges/rules.svg" alt="Rules · YARA">
  <img src="./assets/badges/runtime.svg" alt="Runtime · Frida">
  <img src="./assets/badges/apk.svg" alt="APK · Androguard">
</p>

I use Burp Suite and mitmproxy to inspect web traffic, and Ghidra to examine compiled code.

### Programming and machine learning

<p align="center">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Python-Dark.svg" alt="Python" width="48">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/C.svg" alt="C" width="48">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/CPP.svg" alt="C++" width="48">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Java-Dark.svg" alt="Java" width="48">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/ScikitLearn-Dark.svg" alt="scikit-learn" width="48">
</p>

Python, C, C++, Java, and SQL. My detection projects use scikit-learn, XGBoost, and LightGBM.

### Backend and developer tools

<p align="center">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Linux-Dark.svg" alt="Linux" width="48">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Flask-Dark.svg" alt="Flask" width="48">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Docker.svg" alt="Docker" width="48">
  <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Git.svg" alt="Git" width="48">
</p>

I build dashboards with Flask, run services on Linux with Docker, and use PostgreSQL to reconcile retail transactions.

## Experience and credentials

| Internship | Work |
| :--- | :--- |
| **Penetration Testing Intern** · Hack Secure<br>Apr–May 2025 | Practiced web application assessments covering injection, cross-site scripting, and access control. |
| **Cybersecurity Intern** · Hacktify Cyber Security<br>Feb–Apr 2025 | Worked through web security and capture-the-flag exercises involving request forgery and access control. |

- **Microsoft Certified: Security, Compliance, and Identity Fundamentals** (SC-900) · 920/1000
- **Google IT Support Professional Certificate** · Google / Coursera
- **DevOps Fundamentals** and **DevOps, Agile and Design Thinking** · IBM Career Education Program

## 🔥 Contribution streak

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api/streak?username=CRAzyAbd&amp;theme=vue-dark&amp;bg_color=091c1a&amp;text_color=d9fff0&amp;border_color=205c4b&amp;title_color=4dffb4&amp;icon_color=4dffb4" alt="All-time total contributions, current streak, and longest streak for CRAzyAbd" width="660">
</p>

### Activity graph

[![Abdullah’s recent GitHub contributions by day](https://github-readme-activity-graph.vercel.app/graph?username=CRAzyAbd&bg_color=091c1a&color=b4d9d0&line=4dffb4&point=effff8&area=true&area_color=205c4b&hide_border=true&hide_title=true&radius=12)](https://github.com/search?q=author%3ACRAzyAbd&type=commits&s=committer-date&o=desc)

[Browse my public commits →](https://github.com/search?q=author%3ACRAzyAbd&type=commits&s=committer-date&o=desc)

## ☕ Let’s connect

<p align="center">
  <a href="https://www.linkedin.com/in/abdullah-ahsan-b38398221"><img src="./assets/badges/linkedin.svg" alt="LinkedIn · Connect"></a>
  <a href="https://crazyabd.github.io/"><img src="./assets/badges/portfolio.svg" alt="Portfolio · Explore"></a>
  <a href="https://github.com/CRAzyAbd?tab=repositories"><img src="./assets/badges/github.svg" alt="GitHub · Repositories"></a>
</p>

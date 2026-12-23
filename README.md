<img src="./assets/abdullah.svg" width="100%" alt="Abdullah Ahsan (HACKffee) — Detection engineering and Android security">

<p align="center">
  <a href="https://crazyabd.github.io/"><b>Portfolio</b></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/abdullah-ahsan-b38398221"><b>LinkedIn</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/CRAzyAbd?tab=repositories"><b>All repositories</b></a>
</p>

I’m Abdullah, a computer science student specializing in **Cybersecurity and Digital Forensics** at VIT Bhopal. I build security tools that show which requests, packets, or process behaviors triggered an alert.

## Currently building [GlassCage](https://github.com/CRAzyAbd/glasscage) & Upgrading [NIGHTWATCH](https://github.com/CRAzyAbd/nightwatch)

GlassCage is an interactive Android malware sandbox in development. I want to compare the permissions an app requests with what it actually does when I open it.

The early prototypes [read APK permissions](https://github.com/CRAzyAbd/glasscage/blob/main/analyzer.py) with Androguard, [trace screen changes](https://github.com/CRAzyAbd/glasscage/blob/main/dynamic_analyzer.py) with Frida, and [log outbound HTTP requests](https://github.com/CRAzyAbd/glasscage/blob/main/network_monitor.py) with mitmproxy.

## Detection projects

| Project | How it works |
| :--- | :--- |
| **[NIGHTWATCH](https://github.com/CRAzyAbd/nightwatch)**<br>Web firewall | A Flask proxy checks IP reputation, then uses 30 rules and three ML models to decide which requests to block. [See the dashboard](https://github.com/CRAzyAbd/nightwatch/blob/main/screenshots/01-overview-dark.png) |
| **[NIDS-ML](https://github.com/CRAzyAbd/nids-ml)**<br>Network IDS | I extract 36 features per network flow from packets captured with Scapy. A Random Forest classifies known attacks and an Isolation Forest flags unusual traffic. [Explore the alerts](https://github.com/CRAzyAbd/nids-ml/blob/main/assets/screenshots/dashboard-alerts.png) |
| **[Keylogger Detector](https://github.com/CRAzyAbd/keylogger-detector)**<br>Linux monitor | It flags processes that read a keyboard device and connect to a remote host at regular intervals, without recording keystrokes. [Read the scoring logic](https://github.com/CRAzyAbd/keylogger-detector/blob/main/detector/scoring.py) |

## Beyond security

I built [RetailPulse](https://github.com/CRAzyAbd/RetailPulse) to reconcile PostgreSQL reports against retail transactions and [SoloSystem](https://github.com/CRAzyAbd/SoloSystem) to turn my daily routines into quests in an offline Android app.

<details>
<summary><b>Toolkit &amp; credentials</b></summary>

- **Languages** · Python, SQL, C, C++, Java
- **Security** · Burp Suite, Scapy, YARA, Frida, Androguard, mitmproxy, Ghidra
- **Development** · Linux, Git, Docker, Flask, PostgreSQL, scikit-learn
- **Certifications** · Microsoft SC-900, Google IT Support Professional Certificate, IBM DevOps Fundamentals, AWS Fundamentals

</details>

# ☁️ Cloud Security for SOC L1 Analysts

> A free, interactive learning platform covering everything a Tier 1 SOC analyst needs to know about cloud security — without the fluff.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Site-38bdf8?style=for-the-badge)](YOUR-GITHUB-PAGES-LINK)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Modules](https://img.shields.io/badge/Modules-5-818cf8?style=for-the-badge)]()

---

## 🎯 Who This Is For

You're a SOC L1 analyst (or aspiring to be one). Your job is to monitor alerts, triage incidents, investigate suspicious activity, and escalate. You'll encounter cloud environments every day — AWS, Azure, or GCP.

**You don't need to become a cloud engineer. You need to understand it well enough to detect when it's being attacked.**

---

## 📚 What's Inside

| Module | Topic | Key Focus |
|--------|-------|-----------|
| 01 | Cloud Basics | IaaS/PaaS/SaaS · Shared Responsibility · Cloud Concepts |
| 02 | Core Cloud Services | IAM · Storage · Compute · Networking · Azure AD |
| 03 | Attack Techniques | MITRE ATT&CK for Cloud · Real breaches · Attack lifecycle |
| 04 | Logs & SIEM | CloudTrail · Azure AD Logs · GuardDuty · Log pipeline |
| 05 | Incident Response | Triage · Playbooks · Evidence checklist · Severity scoring |

**Bonus:** IOC Cheat Sheet + Study Priority Guide

---

## ✨ Features

- 🔄 **Interactive attack lifecycle** — click each MITRE ATT&CK stage to learn what to detect
- 📋 **4 incident response playbooks** — Exposed Keys, Cryptomining, Public S3, Impossible Travel
- ✅ **Interactive evidence checklist** — check items off as you collect evidence
- 🧠 **Real-world breach analysis** — Capital One, Tesla, SolarWinds, Lapsus$
- 📺 **20+ curated YouTube links** — best free videos per module
- 💡 **SOC callouts** — every concept includes what YOU should alert on

---

## 🚀 How to Use

### Option 1: GitHub Pages (Recommended)
1. Fork this repository
2. Go to Settings → Pages → Source: main branch / root
3. Visit `https://YOUR-USERNAME.github.io/cloud-soc-l1`

### Option 2: Run Locally
```bash
git clone https://github.com/YOUR-USERNAME/cloud-soc-l1.git
cd cloud-soc-l1
# Just open index.html in your browser — no build step needed
open index.html
```

---

## 🗺️ Learning Roadmap

```
Week 1  →  Module 1: Cloud Basics + Shared Responsibility Model
Week 2-3 → Module 2: IAM (most important!) + Storage + Compute
Week 4-5 → Module 3: Attack Techniques + Real-World Breaches
Week 6-7 → Module 4: CloudTrail + Azure AD Logs + SIEM Pipeline
Week 8+  → Module 5: IR Playbooks + Evidence Collection (ongoing)
```

**Hands-on tip:** Set up a free AWS account → enable CloudTrail → create a test IAM user → make API calls → find them in CloudTrail → forward to free Elastic trial → write one detection rule. That one exercise beats a week of reading.

---

## 🔴 Top 5 IOCs Every SOC Analyst Must Know

| IOC | What It Means |
|-----|---------------|
| `StopLogging` API call | Attacker disabling audit trail — critical |
| New IAM admin at 2AM | Persistence backdoor being created |
| Root account login | Never normal — always investigate |
| S3 GetObject × thousands from external IP | Active data exfiltration |
| Login from impossible location | Account compromise |

---

## 🛠️ Tech Stack

- Pure HTML5, CSS3, JavaScript — zero dependencies
- No frameworks, no build tools, no npm
- Single file — open and learn anywhere

---

## 🤝 Contributing

Found an error? Want to add a module? PRs are welcome.

1. Fork the repo
2. Create a branch: `git checkout -b fix/module-3-correction`
3. Commit your changes
4. Open a Pull Request

---

## 📄 License

MIT License — use it, share it, build on it.

---

## ⭐ If This Helped You

Give it a star. It helps others find it. 🙏

---

*Built for the cybersecurity community. Not affiliated with AWS, Azure, or GCP.*

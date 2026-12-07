# DG Interns Hub - Week 7: Burp Suite Web Application Testing

**Topic:** Burp Suite Community, web recon, IDOR/access control, VAPT-style reporting
**Deadline:** 6 December 2026, 11:59 PM

## 1. Folder structure
```
DG Interns Hub
└── Week 7
    ├── Notes/                      Q1-Q8 theory answers (one file per question)
    ├── Writeups/                   PortSwigger labs + TryHackMe Burp Repeater room
    ├── Findings/
    │   └── Burp Screenshots/       Proxy, Repeater, Intruder, site map, ffuf/gobuster
    ├── VAPT Report/                12-15 page report PDF + 8-10 slide deck
    ├── Cheat Sheet/                HTTP Header or Status Code cheat sheet (28 entries)
    ├── Week7_Weekly_Report.pdf     Weekly work report
    ├── Week7_Weekly_Presentation.pptx
    └── README.md
```

## 2. Theory (Notes)
| File | Topic |
|---|---|
| Q1 | Intercepting proxy, HTTPS interception, Burp CA, 127.0.0.1:8080 |
| Q2 | Burp modules table and Community limits |
| Q3 | HTTP methods, status codes (13), headers, cookies, CORS, content types |
| Q4 | Passive vs active recon, robots.txt, sitemap.xml, JS files, parameters |
| Q5 | Wordlists, ffuf vs gobuster vs dirsearch, rate limiting |
| Q6 | Intruder attack types with examples |
| Q7 | Broken access control, IDOR, MITRE T1078, detection |
| Q8 | Professional finding anatomy and template |

## 3. Lab work
| Area | Platform | Status |
|---|---|---|
| Getting Started with Burp Suite | PortSwigger | Completed, see Writeups |
| Access control (2 labs) | PortSwigger | Completed, see Writeups |
| Authentication (2 labs) | PortSwigger | Completed, see Writeups |
| File path traversal (1 lab) | PortSwigger | Completed, see Writeups |
| Burp Suite: Repeater | TryHackMe | Completed, see Writeups |

## 4. Hands-on tasks
| Task | Targets | Output location |
|---|---|---|
| Setup and interception (FoxyProxy, CA cert, DVWA login) | DVWA | Findings/Burp Screenshots |
| Recon and site map (5 endpoints, 3 parameters per target) | Juice Shop, TestPHP | Findings/Burp Screenshots |
| Vulnerability testing (3+ confirmed, Repeater + Intruder) | Juice Shop, DVWA, TestPHP | Findings, VAPT Report |
| Directory discovery (ffuf/gobuster + SecLists) | Juice Shop, DVWA | Findings/Burp Screenshots |
| VAPT report and slides | All | VAPT Report |
| Cheat sheet | - | Cheat Sheet |

## 5. Tools used
Burp Suite Community, FoxyProxy, ffuf / gobuster, SecLists, Docker (Juice Shop), DVWA, Firefox.

## 6. Rules followed
- Only local/host-only targets and TestPHP with light, non-disruptive testing.
- Free tools only; no vulnerable VM exposed to the internet.
- Scans rate-limited.

## 7. Key learnings
- Burp Repeater shows how much a server trusts client-side values (IDs, roles, hidden fields).
- Access control must be enforced server-side on every request.
- A finding is only useful if it has repeatable steps, evidence, impact and a fix.

## 8. Links
- LinkedIn concept post: https://lnkd.in/p/dsNd2C3s
- LinkedIn weekly post: https://lnkd.in/p/d_qT3eA8

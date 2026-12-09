
# 🔍 Web Application Reconnaissance Checklist

**Maintained by:** [Harmony Sitadima (The Cyber Boi)](https://himalayas.app/@thecyberboi) — Founder of **HarcyTech Technologies** | Oguta, Imo State, Nigeria

**GitHub:** [@thecyberboi-ht](https://github.com/thecyberboi-ht)  
**Himalayas:** [Harmony Sitadima](https://himalayas.app/@thecyberboi)  
**X:** [@thecyberboi_ht](https://x.com/thecyberboi_ht)

A structured, repeatable methodology for attack surface mapping, subdomain enumeration, and asset discovery during authorized penetration tests and bug bounty engagements.

> ⚠️ **Disclaimer:** Use this checklist strictly on systems and domains where you have explicit written authorization or within legal bug bounty program scopes.

---

## 1. Passive Reconnaissance & OSINT

Gather intelligence without directly sending traffic to the target infrastructure.

- [ ] **WHOIS & ASN Lookup:** Identify IP ranges, netblocks, and registered organization details (`whois`, `bgp.he.net`).
- [ ] **Certificate Transparency Logs:** Extract subdomains from SSL/TLS certificates (`crt.sh`, CertSpotter).
- [ ] **Passive DNS & Search Engines:** Query historical DNS records and run Google/GitHub dorks (`site:target.com`, `org:target`).
- [ ] **Code & Secret Leaks:** Check public GitHub repositories, Gists, and Pastebin for exposed API keys, `.env` files, or internal URLs. Never access or use exposed secrets.
- [ ] **Employee & Tech Stack OSINT:** Identify naming conventions, cloud providers (AWS, Azure, GCP), and third-party SaaS integrations.

---

## 2. Subdomain Enumeration & DNS Analysis

Expand the target attack surface by discovering forgotten or staging hosts.

- [ ] **Passive Subdomain Discovery:** Aggregate results using tools like `subfinder` and `amass`.
- [ ] **Active DNS Brute-Forcing:** Resolve common and target-specific wordlists (`ffuf`, `puredns`) only when permitted by the engagement scope.
- [ ] **DNS Record Inspection:** Check `A`, `AAAA`, `CNAME`, `MX`, `TXT` (SPF/DMARC), and `NS` records (`dig`, `dnsx`).
- [ ] **Subdomain Takeover Checks:** Verify dangling `CNAME` records pointing to unclaimed cloud buckets or SaaS pages without attempting unauthorized takeover.

---

## 3. Live Host Probing & Fingerprinting

Filter discovered hosts down to active web services and identify underlying technologies.

- [ ] **HTTP/HTTPS Probing:** Identify live web servers, status codes, page titles, and redirects (`httpx`).
- [ ] **Port & Service Scanning:** Scan non-standard web ports (`8080`, `8443`, `8000`, `3000`) on in-scope IPs (`nmap`, `naabu`).
- [ ] **Technology & WAF Detection:** Fingerprint web frameworks, CMS versions, reverse proxies, and Web Application Firewalls (`whatweb`, Wappalyzer, `wafw00f`).
- [ ] **Visual Inspection:** Capture screenshots of live endpoints to quickly spot admin panels, login portals, and default pages (`gowitness`).

---

## 4. Content & Endpoint Discovery

Map hidden directories, API routes, and client-side logic.

- [ ] **Crawl & Spider:** Extract links, forms, and endpoints from live pages (`katana`, `gospider`).
- [ ] **JavaScript File Analysis:** Review JavaScript files to uncover API endpoints, internal paths, and accidentally exposed sensitive information. Do not use exposed credentials.
- [ ] **Directory & File Brute-Forcing:** Test for backup files, configuration files, and unlinked routes (`ffuf`, `feroxbuster`) only where explicitly authorized.
- [ ] **robots.txt & sitemap.xml:** Review disallowed paths and indexed site structures.
- [ ] **Parameter Discovery:** Identify GET/POST query parameters (`arjun`, `paramspider`).

---

## 5. Documentation & Prioritization

Organize findings before transitioning to active vulnerability testing.

- [ ] **Tag High-Value Targets:** Prioritize authentication portals, file upload handlers, API gateways, and staging/dev environments.
- [ ] **Log Scope Verification:** Double-check that every discovered IP and subdomain belongs to the authorized target before active testing.
- [ ] **Document Findings:** Record evidence, affected assets, testing dates, and remediation recommendations.

---

## 🤝 Connect

- **GitHub:** https://github.com/thecyberboi-ht
- **Himalayas:** https://himalayas.app/@thecyberboi
- **X:** https://x.com/thecyberboi_ht

**Organization:** HarcyTech Technologies  
**Location:** Oguta, Imo State, Nigeria

---

*Building Technology. Creating Possibilities.*

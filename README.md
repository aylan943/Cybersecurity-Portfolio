# 🔐 Cybersecurity Portfolio — Aylan HANIFI

Ingénieur Réseaux & Cybersécurité (Bac+5, Polytech Paris-Saclay) — certifié eJPT.  
Disponible immédiatement — Paris · [LinkedIn](https://linkedin.com/in/aylan-hanifi) · aylan.hanifi9@gmail.com

---

## Projets

### 01 · Audit GRC — Compte de stockage Azure
**Mots-clés :** `GRC` `Azure` `NIST CSF` `ISO 27001` `ANSSI` `Analyse de risques`

Évaluation complète des risques sur un environnement Azure intentionnellement mal configuré, reproduisant les erreurs les plus courantes rencontrées en entreprise.

- 5 vulnérabilités identifiées (accès anonyme blob, clés sans rotation, réseau ouvert, logs désactivés)
- 3 risques CRITIQUES (score 20/25) — registre des risques Probabilité × Impact
- Mapping de 8 contrôles aux frameworks NIST CSF 2.0, CIS Controls v8, ISO 27001:2022 et ANSSI
- Rapport GRC complet avec plan de remédiation priorisé R1–R5

📄 [Voir le rapport](./01-GRC-Azure/Rapport_GRC_Azure.pdf)

---

### 02 · Lab Active Directory — Infrastructure IAM virtualisée
**Mots-clés :** `Active Directory` `Windows Server 2022` `VMware` `IAM` `SOC` `Event IDs`

Déploiement complet d'une infrastructure Active Directory sous VMware Workstation, simulant un environnement d'entreprise réel.

- Contrôleur de domaine (forêt starter.local), jonction poste client WKS-CLIENT01
- Création d'OU et provisionnement de 3 comptes utilisateurs (marie.dupont, thomas.bernard, sophie.laurent)
- Analyse des Event IDs de sécurité (4624, 4625, 4720, 4732, 4741) et corrélation SOC
- Export des logs .evtx pour intégration SIEM

📄 [Voir le rapport](./02-AD-Lab/Rapport_AD_starterlocal.pdf)

---

### 03 · Analyse de risques EBIOS RM — Opérateur de fibre optique
**Mots-clés :** `GRC` `EBIOS RM` `ANSSI` `Analyse de risques` `MITRE ATT&CK` `RGPD`

Application des 5 ateliers de la méthode EBIOS Risk Manager (ANSSI) à Fibralys, un opérateur de fibre fictif.

- 5 valeurs métier et 5 événements redoutés cotés en gravité (G1 à G4)
- 3 scénarios stratégiques et opérationnels : ransomware, hacktivisme, vol de données clients
- Cotation des parties prenantes de l'écosystème et mapping MITRE ATT&CK
- Plan de traitement de 15 mesures priorisées, avec évaluation du risque résiduel

📄 [Voir le rapport](./03-EBIOS-RM/Analyse_EBIOS_RM.pdf)

---

## Certifications

| Certification | Organisme | Année |
|---|---|---|
| Certified in Cybersecurity (CC) | ISC2 | 2026 |
| eLearnSecurity Junior Penetration Tester (eJPT) | INE Security | 2025 |
| Google Cybersecurity Professional Certificate V2 | Coursera | 2025 |
| MOOC SecNumAcadémie | ANSSI | 2023 |

---

## Stack technique

**SOC / Défense** — SentinelOne EDR · Splunk · Event Viewer · Wireshark · Analyse de logs  
**GRC / Conformité** — EBIOS RM · ISO 27001 · NIST CSF · CIS Controls · ANSSI · NIS2 · DORA  
**IAM** — Active Directory · LDAP · SAML · OAuth 2.0 · RBAC · PAM  
**Offensif** — Kali Linux · Nmap · Metasploit · Burp Suite · OWASP · CTF TryHackMe  
**Cloud** — Azure (Entra ID · RBAC · Defender for Cloud)  
**Dev** — Python · Bash · SQL

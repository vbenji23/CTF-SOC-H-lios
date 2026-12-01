# 🛡️ SOC Hélios — CTF Blue Team

CTF **défensif** jouable dans le navigateur : tu es analyste N1 au SOC d'*Hélios Énergie*, un fournisseur d'électricité fictif. Une attaque est en cours. Tu dois trier les alertes, enquêter dans les logs et proposer les bonnes mesures de confinement.

> Contrairement à mes autres CTF (Baie 42, Nébula Air, Station Polaris), ici on n'attaque rien : **on défend**.

## 🎮 Jouer

- En ligne : `https://vbenji23.github.io/CTF-SOC-H-lios/`
- En local : ouvre `index.html` dans un navigateur. Aucun serveur ni aucune dépendance.

## 🧰 La console SOC

| Onglet | Rôle |
|---|---|
| 🚨 Alertes | File de 9 alertes à qualifier en vrai ou faux positif |
| 🔎 Explorateur de logs | ~400 événements (Windows/Sysmon, proxy, pare-feu, DNS, mail, VPN) avec une syntaxe de recherche `champ:valeur`, exclusion `-` |
| ✉️ Courriels | Passerelle mail avec les en-têtes bruts |
| 🖥️ Endpoints | Arbre de processus de type EDR |
| 🛰️ Threat intel | Réputation d'IP, de domaines et de hash |
| 📋 Contexte | Changements planifiés, absences, tickets, inventaire |
| 🎯 Missions | 13 questions en 7 phases, avec indices payants |

## 🧠 Compétences travaillées

- Triage d'alertes et élimination des faux positifs
- Analyse d'en-têtes d'e-mail (SPF/DKIM, `Received`, typosquat)
- Lecture d'événements Windows (4624, 4625, 4688, 4698, 5140, 7045, Sysmon 10/11)
- Décodage de PowerShell encodé (Base64 UTF-16LE)
- Détection de beaconing C2
- Vol d'identifiants LSASS et mouvement latéral
- Détection d'exfiltration (rclone → stockage cloud)
- Mapping MITRE ATT&CK et rédaction de rapport d'incident

## 🔐 Anti-triche

Les réponses ne sont jamais stockées en clair : le site compare uniquement des empreintes SHA-256. Le flag final dépend de ton identifiant d'analyste.

## ⚠️ Avertissement

Tout est fictif : entreprise, personnes, IP, domaines et hash. Projet pédagogique réalisé dans le cadre de ma formation en cybersécurité à Guardia Cybersecurity School.

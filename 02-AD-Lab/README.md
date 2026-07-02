# Lab Active Directory — Windows Server 2022

Déploiement d'une infrastructure Active Directory complète sous VMware, simulant un environnement d'entreprise réel.

## Ce qui a été fait

- Contrôleur de domaine `SRV-DC01` — forêt `starter.local`, DNS intégré
- Jonction du poste client `WKS-CLIENT01` au domaine
- Création d'une OU `StarterUsers` et provisionnement de 3 comptes utilisateurs
- Analyse des Event IDs de sécurité (4624, 4720, 4732, 4741) dans l'Event Viewer
- Export des logs `.evtx` pour intégration SIEM

## Stack

`Windows Server 2022` `VMware Workstation` `Active Directory` `DNS` `IAM` `SOC`

## Rapport complet

📄 [Rapport_AD_starterlocal.pdf](./Rapport_AD_starterlocal.pdf)


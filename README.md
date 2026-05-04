# 🌐 Cisco Network Lab — Switching, Routage, DHCP & DNS (Packet Tracer)

> Lab réalisé sur **Cisco Packet Tracer** pour construire un réseau type “entreprise” : **plusieurs LAN**, **routage inter‑LAN**, services **DHCP** et **DNS**, et validation complète de la connectivité (ping + navigation web).

---

## 🎯 Objectifs

- Concevoir une infrastructure réseau **multi‑LAN**
- Mettre en place le **routage** entre réseaux
- Déployer un serveur **DHCP** pour l’attribution automatique des adresses IP
- Déployer un serveur **DNS** pour la résolution de noms
- Tester et dépanner la communication inter‑réseaux (ping, DNS, HTTP)

---

## 🧰 Technologies & outils

- **Cisco Packet Tracer**
- **Switch(s) Cisco** (L2)
- **Routeur Cisco** (routage inter‑LAN)
- **Serveur DHCP**
- **Serveur DNS**
- **Serveur Web**
- **PC / Laptop clients**

---

## 🗺️ Architecture du lab

### 🔧 Composants
- Plusieurs **LAN** interconnectés via un **routeur central**
- Un serveur **DHCP** (distribution IP)
- Un serveur **DNS** (résolution de noms)
- Un serveur **Web** (validation applicative via HTTP)
- Des machines clientes (PC/Laptop)

### 🧠 Fonctionnement attendu
- Les clients reçoivent automatiquement :
  - une **adresse IP**
  - un **masque**
  - une **passerelle**
  - un **DNS**
- Les machines des différents LAN communiquent via le **routage**
- Les noms (`intranet.helpdesk`) se résolvent via le **DNS**
- Le serveur web est accessible depuis tous les LAN (si autorisé)

---

## ✅ Mise en place (résumé des étapes)

### 1) Création des LAN + câblage
- Ajout des switchs, routeur, serveurs et clients
- Câblage correct (PC ↔ switch, switch ↔ routeur, serveurs ↔ switch)

### 2) Configuration IP de base
- Plan d’adressage cohérent (un sous‑réseau par LAN)
- Configuration des interfaces du routeur (passerelles de chaque LAN)

### 3) Routage inter‑LAN
- Activation du routage entre les réseaux connectés
- Vérification des routes (selon la topologie)

### 4) Mise en place du DHCP
- Création des pools DHCP :
  - réseau, masque
  - passerelle par défaut
  - DNS
  - plage d’adresses
- Vérification : les clients récupèrent une IP automatiquement

### 5) Mise en place du DNS
- Création d’enregistrements (A / CNAME) selon besoin
- Vérification : résolution de noms depuis chaque LAN

### 6) Ajout du serveur Web + validation
- Configuration du serveur web (page simple)
- Vérification accès HTTP via IP puis via nom DNS

---

## 🔐 Bonnes pratiques appliquées

- ✅ Plan d’adressage clair et cohérent (facilite le troubleshooting)
- ✅ Passerelles correctement configurées (routage fiable)
- ✅ Isolation logique des LAN (structure type entreprise)
- ✅ DNS interne pour limiter la dépendance à l’externe
- ✅ Vérification progressive : L1/L2 → IP → routage → DHCP → DNS → applicatif (HTTP)

---

## 🧪 Tests & vérifications

### Connectivité
- Ping intra‑LAN (client → passerelle)
- Ping inter‑LAN (client LAN1 → client LAN2)
- Ping vers serveurs (DHCP/DNS/Web)

### Services
- ✅ DHCP : attribution automatique IP + gateway + DNS
- ✅ DNS : résolution des noms (`intranet.helpdesk`)
- ✅ Web : accès HTTP depuis plusieurs LAN

---

## 📌 Ce que j’ai appris

- Rôle des équipements : **switch vs routeur**
- Logique du **routage inter‑réseaux** dans une architecture multi‑LAN
- Mise en place et utilité d’un **DHCP** (réduction des erreurs, rapidité)
- Importance d’un **DNS** interne (confort + standard entreprise)
- Méthode de dépannage réseau :
  - vérifier câblage / interfaces
  - ping passerelle
  - ping inter‑réseaux
  - vérifier DHCP puis DNS puis application

---

## 📬 Contact
Pour toute question : **ymansouri.pro@gmail.com**

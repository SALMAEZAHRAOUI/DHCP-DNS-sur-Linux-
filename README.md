# Mise en place d’un serveur DHCP & DNS sous Linux (Bind9 + ISC-DHCP)

Mini-projet réalisé dans le cadre du module **Administration des systèmes et réseau** (EST Sidi Bennour – Filière ISITW).  
Objectif : mettre en place un **serveur DHCP** (attribution dynamique d’IP) et un **serveur DNS** (résolution de noms), avec **DNS primaire + DNS secondaire**, puis tester côté client.

---

## 👩‍💻 Réalisé par
- EZAHRAOUI Salma  
- HAMOUCHI Jihane  
- HAMMOUGUAAssiya  

Année universitaire : **2024/2025**

---

## 🎯 Objectifs du projet
- Configurer un serveur **DHCP** pour distribuer automatiquement :
  - Adresse IP
  - Masque
  - Passerelle
  - DNS
- Mettre en place un serveur **DNS primaire** et un **DNS secondaire** avec **Bind9**
- Configurer un **client** et vérifier :
  - Attribution IP (DHCP)
  - Résolution DNS (nslookup/dig)

---

## 🧰 Technologies & Outils
- **Linux (Ubuntu/Debian)**
- **ISC-DHCP-Server** (DHCP)
- **Bind9** (DNS)
- Outils de test : `ip a`, `dhclient`, `systemctl`, `nslookup`, `dig`

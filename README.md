# 🛡️ Passerelle Zero Trust (ZTNA) & Bastion d'Administration Sécurisé

> **Projet personnel d'ingénierie Réseaux & Cybersécurité**  
> **Auteur :** Rayan Mezouni (BUT3 Réseaux & Télécoms · Alternant Réseau & Sécurité chez Fidsud)  
> **Statut :** Configuration prête, déploiement et mesures en cours  
> **Technologies :** Linux Debian, WireGuard, Docker Compose, Traefik, Authelia (SSO / MFA), Let's Encrypt TLS

---

## 📋 Présentation du projet

Ce projet implémente une architecture **Zero Trust Network Access (ZTNA)** et un bastion d'administration hybride **Cloud-Edge**.  
Il répond à une problématique majeure des infrastructures modernes : **comment administrer et exposer des services internes à distance sans ouvrir aucun port entrant sur le réseau local et sans accorder un accès réseau excessif comme le ferait un VPN classique ?**

```
[ Administrateur / Nomade ]
           │
           │ HTTPS (TLS + MFA TOTP)
           ▼
┌──────────────────────────────────────────────┐
│  PASSERELLE CLOUD (VPS Linux durci)          │
│  - Traefik Reverse-Proxy (TLS Let's Encrypt) │
│  - Authelia Identity Provider (SSO + MFA)    │
│  - Endpoint WireGuard Hub (wg0)              │
└──────────────────────────────────────────────┘
           │
           │ Tunnel chiffré WireGuard (Sortant uniquement)
           ▼
┌──────────────────────────────────────────────┐
│  ENVIRONNEMENT LOCAL (Edge / Lab)            │
│  - Client WireGuard Spoke                    │
│  - Bastion d'administration & Docker         │
│  - 0 port entrant ouvert sur le routeur      │
└──────────────────────────────────────────────┘
```

---

## 🎯 Objectifs techniques

1. **Zéro exposition publique directe :** Aucun port d'administration (SSH, consoles web de lab) n'est exposé sur l'adresse IP publique de la box ou du routeur local.
2. **Authentification forte systématique (Zero Trust) :** Chaque requête HTTP vers un sous-domaine d'administration passe par un contrôle d'identité strict avec **authentification multifacteur (MFA TOTP)** gérée par Authelia.
3. **Chiffrement point-à-point robuste :** Liaison chiffrée entre la passerelle Cloud et le réseau local via le protocole moderne **WireGuard** (cryptographie ChaCha20-Poly1305).
4. **Cloisonnement applicatif :** Déploiement 100 % conteneurisé sous Docker avec réseaux isolés (bridge internes) pour éviter les mouvements latéraux en cas de compromission.

---

## 📂 Arborescence du dépôt

```
zero-trust-ztna-gateway/
├── README.md                          # Documentation principale et guide d'architecture
├── docker-compose.yml                 # Orchestration des services (Traefik, Authelia, Redis)
├── config/
│   ├── traefik/
│   │   ├── traefik.yml.example        # Configuration statique Traefik & entrypoints
│   │   └── dynamic_conf.yml.example   # Routeurs, middlewares de sécurité et headers HTTP
│   └── authelia/
│       ├── configuration.yml.example  # Règles de contrôle d'accès (RBAC) et politique MFA
│       └── users_database.yml.example # Base d'utilisateurs et rôles
└── wireguard/
    ├── wg0-hub-vps.conf.example       # Configuration de l'interface WireGuard sur le VPS
    └── wg0-spoke-edge.conf.example    # Configuration de l'agent WireGuard sur le lab local
```

---

## 🚀 Déploiement rapide

### 1. Prérequis
* Un serveur virtuel (VPS Linux Debian/Ubuntu) avec une adresse IPv4 publique.
* Un nom de domaine configuré avec deux enregistrements `A` vers le VPS (`auth.mondomaine.fr` et `bastion.lab.mondomaine.fr`).
* Docker Engine (>= 24.0) et Docker Compose (>= 2.20).
* Le paquet `wireguard-tools` installé sur le VPS et sur la machine locale.

### 2. Configuration WireGuard
Sur le VPS (Hub) :
```bash
# Génération des clés
wg genkey | tee privatekey | wg pubkey > publickey
# Copier et adapter wireguard/wg0-hub-vps.conf.example dans /etc/wireguard/wg0.conf
sudo systemctl enable --now wg-quick@wg0
```

### 3. Lancement de la stack applicative
```bash
# Créer les fichiers réels (ignorés par Git) à partir des modèles
for f in config/*/*.example; do cp "$f" "${f%.example}"; done

# Remplacer example.com, l'email ACME, puis les 3 secrets (un tirage par secret)
openssl rand -hex 32

# Générer le hash du mot de passe à placer dans users_database.yml
docker run --rm -it authelia/authelia:4.39.28 authelia crypto hash generate argon2

docker compose up -d
```

### 4. Enrôlement MFA
À la première connexion, le code de vérification est écrit dans `config/authelia/notification.txt`.

---

## 🔒 Objectifs de sécurité (mesures à venir)

Ces objectifs seront vérifiés après le déploiement. Les résultats réels remplaceront cette section.

| Objectif | Vérification prévue |
| :--- | :--- |
| Aucun port entrant ouvert côté réseau local | Scan Nmap externe de l'IP publique locale |
| VPS limité à `80/TCP`, `443/TCP`, `51820/UDP` et au port SSH | Scan Nmap externe du VPS |
| Accès au bastion impossible sans MFA | Requêtes sans session et avec un seul facteur |
| Blocage des tentatives répétées | Test de la régulation Authelia et du rate-limit Traefik |
| Note A+ au test TLS | SSL Labs |
| Surcoût de latence du tunnel inférieur à 15 ms | Comparaison avec et sans tunnel |

---

## 📈 Perspectives d'évolution
* Intégration d'un annuaire d'entreprise distant (LDAP / Active Directory) pour l'authentification unifiée.
* Support des clés matérielles FIDO2 / WebAuthn (YubiKey).
* Export des métriques de trafic Traefik vers une pile de monitoring Prometheus / Grafana.

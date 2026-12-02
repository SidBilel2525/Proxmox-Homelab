# 🖥️ Mon homelab Proxmox

🌐 **Langue :** [English](README.md) | Français

Un homelab Proxmox VE hébergé sur un Lenovo ThinkCentre Tiny, avec un accès distant privé grâce à Tailscale et HTTPS.

## :mag: Présentation du projet

**Statut :** Terminé

J’ai créé ce homelab afin de gérer mon Lenovo ThinkCentre depuis mon réseau domestique ou à distance, au moyen de l’interface Web de Proxmox.

Une machine virtuelle Ubuntu Server utilise Tailscale comme routeur de sous-réseau et NGINX comme serveur mandataire inverse. Un sous-domaine personnalisé permet d’accéder au tableau de bord Proxmox en HTTPS sans avoir à saisir son numéro de port.

Les appareils distants se connectent par Tailscale. Aucune redirection de port n’a été configurée sur le routeur.

L’hébergement d’un site WordPress sur une autre machine virtuelle Ubuntu Server fera l’objet d’un projet distinct.

## Matériel et logiciels

| Composant | Configuration |
| --- | --- |
| Hôte | Lenovo ThinkCentre Tiny |
| Processeur | Intel Core i5-7400T |
| Mémoire | RAM DDR4 |
| Stockage | SSD de 256 Go |
| Réseau | Ethernet Gigabit filaire |
| Hyperviseur | Proxmox VE |
| Machine virtuelle d’accès distant | Ubuntu Server |
| VPN | Tailscale |
| Serveur mandataire inverse | NGINX |
| Bureau d’enregistrement et DNS | Porkbun |
| Certificat HTTPS | Let's Encrypt, configuré avec ACME dans Proxmox |

## Architecture réseau

Le ThinkCentre est connecté à mon réseau domestique par Ethernet. Proxmox VE est installé sur le ThinkCentre et héberge une machine virtuelle Ubuntu Server.

La machine virtuelle Ubuntu remplit deux rôles :

- **Routeur de sous-réseau Tailscale :** permet aux appareils autorisés de mon réseau Tailscale d’atteindre à distance l’adresse LAN annoncée de Proxmox.
- **Serveur mandataire inverse NGINX :** reçoit les connexions HTTPS sur le port `443` et les transmet à l’interface Web de Proxmox sur le port `8006`.

La configuration NGINX utilise le **transfert TLS sans déchiffrement** (*TLS passthrough*). Proxmox présente et gère le certificat Let's Encrypt, tandis que NGINX transmet la connexion chiffrée.

Le sous-domaine de gestion se résout vers l’adresse Tailscale de la machine virtuelle Ubuntu. Les appareils doivent être connectés à mon réseau Tailscale pour accéder au sous-domaine, y compris lorsqu’ils se trouvent sur mon réseau domestique.

Proxmox reste également accessible directement par son adresse LAN et le port `8006`, depuis le réseau domestique ou au moyen de la route Tailscale approuvée.

## Installation et configuration

### Proxmox VE

- Création d’une clé USB d’installation Proxmox VE avec Rufus.
- Installation de Proxmox VE sur le SSD du ThinkCentre avec le système de fichiers ext4.
- Configuration du compte root et du nom d’hôte du nœud.
- Accès à l’interface Web de Proxmox depuis mon ordinateur principal avec l’adresse LAN du serveur et le port `8006`.
- Mise à jour de Proxmox VE.

### Accès SSH

- Génération de paires de clés SSH sur mes ordinateurs Windows.
- Ajout des clés publiques au fichier `authorized_keys` de l’hôte Proxmox.
- Connexion à l’hôte Proxmox par SSH.
- Configuration de l’authentification SSH par clé uniquement sur la machine virtuelle Ubuntu.

### Machine virtuelle Ubuntu et Tailscale

- Téléversement de l’image ISO Ubuntu Server dans Proxmox et création d’une machine virtuelle Ubuntu.
- Installation d’Ubuntu Server, mise à jour des paquets et installation de QEMU Guest Agent et de `curl`.
- Configuration d’une adresse LAN statique et de l’accès OpenSSH sur la machine virtuelle.
- Installation de Tailscale sur mes appareils clients et sur la machine virtuelle Ubuntu.
- Activation du transfert IPv4 sur Ubuntu et configuration de la machine comme routeur de sous-réseau Tailscale.
- Annonce et approbation des routes nécessaires à l’accès au homelab.
- Test de l’accès distant depuis un téléphone utilisant les données mobiles.

### Domaine et HTTPS

- Enregistrement d’un domaine auprès de Porkbun et configuration d’un sous-domaine de gestion.
- Création d’identifiants API Porkbun avec les autorisations de lecture et de gestion DNS pour la validation du certificat.
- Enregistrement d’un compte ACME Let's Encrypt dans Proxmox.
- Configuration d’un module de validation DNS Porkbun dans Proxmox.
- Demande d’un certificat et vérification de son émission par Let's Encrypt.

La visionneuse de certificat confirme que le certificat a été émis par Let's Encrypt :

<img width="540" height="626" alt="Certificat Let's Encrypt du domaine de gestion Proxmox" src="https://github.com/user-attachments/assets/f2c6b388-5c63-40d0-a8ed-6d2c719e8585" />

### Serveur mandataire inverse NGINX

- Installation de NGINX et de son module stream sur la machine virtuelle Ubuntu Tailscale.
- Sauvegarde de la configuration NGINX d’origine.
- Configuration de NGINX pour écouter sur le port `443` et transmettre les connexions à Proxmox sur le port `8006`.
- Vérification de la configuration NGINX et activation du service.
- Mise à jour de l’enregistrement DNS du sous-domaine de gestion et test de la résolution de noms.
- Vérification de l’accès au tableau de bord Proxmox par le domaine.

## Tests et résultats

| Test | Résultat attendu | Résultat |
| --- | --- | --- |
| Accès local à Proxmox | Ouvrir l’interface Web de Proxmox depuis le réseau domestique. | Réussi |
| Accès SSH | Se connecter à l’hôte Proxmox depuis un ordinateur Windows configuré à l’aide d’une clé SSH. | Réussi |
| Accès SSH à Ubuntu | Se connecter à Ubuntu à l’aide d’une clé SSH autorisée. | Réussi |
| Accès distant à Proxmox | Atteindre l’adresse LAN de Proxmox sur le port `8006` depuis un appareil connecté à Tailscale à l’extérieur du réseau domestique. | Réussi |
| Certificat HTTPS | Ouvrir le domaine de gestion en HTTPS avec un certificat émis par Let's Encrypt. | Réussi |
| Accès distant par le domaine | Ouvrir le domaine de gestion sans préciser de port depuis un ordinateur portable et un téléphone connectés à Tailscale. | Réussi |

## Dépannage

### Expiration du délai lors de l’enregistrement ACME

Pendant l’enregistrement du compte ACME Let's Encrypt, Proxmox a d’abord signalé une erreur de résolution de noms, puis des délais de connexion expirés.

J’ai vérifié la résolution DNS :

```bash
getent hosts acme-v02.api.letsencrypt.org
```

J’ai testé l’accès au répertoire ACME en utilisant IPv4 :

```bash
curl -4 --connect-timeout 10 --max-time 20 https://acme-v02.api.letsencrypt.org/directory
```

La requête IPv4 a retourné le répertoire ACME correctement. Un test de connexion utilisant l’autre protocole IP a expiré.

J’ai modifié la préférence des adresses dans `/etc/gai.conf` afin que le système privilégie IPv4, puis j’ai relancé l’enregistrement du compte ACME. L’enregistrement et la demande de certificat ont ensuite réussi.

### NGINX pointait vers la mauvaise adresse IP

Le serveur mandataire inverse pointait initialement vers l’adresse LAN de la machine virtuelle Ubuntu plutôt que vers celle de l’hôte Proxmox. J’ai corrigé l’adresse `proxy_pass`, vérifié la configuration et rechargé NGINX :

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Le serveur mandataire pouvait ensuite transmettre les connexions à Proxmox.

### Accès distant par le domaine

Le domaine de gestion fonctionnait sur mon réseau domestique, mais il ne permettait pas d’atteindre l’interface Proxmox à distance par le serveur mandataire inverse.

L’enregistrement DNS pointait initialement vers l’adresse LAN de la machine virtuelle Ubuntu. Un test envoyant la requête vers son adresse Tailscale a confirmé que NGINX pouvait la transmettre à Proxmox à distance.

J’ai modifié l’enregistrement A dans Porkbun pour qu’il pointe vers l’adresse Tailscale d’Ubuntu, puis j’ai vérifié l’accès distant depuis mon ordinateur portable et mon téléphone.

## Références

- [Programme d’installation ISO Proxmox VE — téléchargement officiel](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)
- [Guide d’installation Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/get-started)
- [Documentation Tailscale et Proxmox](https://tailscale.com/docs/integrations/proxmox)
- [Liste de lecture de tutoriels homelab sur YouTube](https://www.youtube.com/playlist?list=PLSuzYIVSEUT4Vcb1DHW6xGvGcm5zci13N)

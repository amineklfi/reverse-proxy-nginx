# Reverse proxy Nginx sécurisé - TGplus

Réalisation professionnelle n°1 - BTS SIO SISR - Épreuve E6 (session 2027)
Auteur : KHELIFI Amine - Lycée Guy Mollet

## Objectif

Mettre en place un reverse proxy Nginx dans la DMZ de l'entreprise TGplus :
toutes les requêtes web passent par lui, en HTTPS, et il les redirige vers
le bon serveur selon le nom de domaine demandé.

## Architecture

| Machine | Zone | Adresse IP | Rôle |
| --- | --- | --- | --- |
| NGINX | DMZ | 192.168.34.103 | Reverse proxy |
| Web1 | DMZ | 192.168.34.101 | Serveur web (Apache) |
| Web2 | DMZ | 192.168.34.102 | Serveur web (Apache) |
| Win2012 | SIEGE | 192.168.22.1 | DNS (web1.tgplus.net, web2.tgplus.net) |
| pfSense | - | 192.168.34.254 (DMZ) | Routeur et pare-feu |

Schéma du réseau : `docs/schema.png` (à ajouter)

## Contenu du dépôt

| Dossier | Contenu |
| --- | --- |
| `conf/` | Fichiers de configuration Nginx (sites-available) |
| `scripts/` | Scripts d'installation et de configuration |
| `tests/` | Procédure de vérification et résultats |
| `docs/` | Schéma, captures d'écran, documentation |

## Fonctionnalités prévues

- [ ] Enregistrements DNS web1.tgplus.net et web2.tgplus.net
- [ ] Un fichier de configuration Nginx par site
- [ ] Certificat SSL (openssl), HTTPS, redirection HTTP vers HTTPS
- [ ] Sécurisation (méthodes GET/HEAD/POST, server_tokens off, règles pfSense)
- [ ] Logs d'accès et d'erreur par site, IP du client dans les logs Apache
- [ ] Script d'installation automatisé

## Vérifications prévues

- `nginx -t` avant chaque rechargement
- `nslookup web1.tgplus.net` depuis un poste client
- `curl -I http://web1.tgplus.net` (redirection vers HTTPS)
- Accès navigateur à chaque site et contrôle du certificat
- Lecture des logs Nginx et Apache

## Avancement

Dépôt en cours de construction : les éléments sont ajoutés au fil de la préparation.

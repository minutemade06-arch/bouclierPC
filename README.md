# 🛡️ Bouclier PC 2027

**Protection gratuite pour Windows 10 et 11** : antivirus, protection web, contrôle parental, anti-arnaque, nettoyage et réparation du PC, le tout dans une seule application en français.

## ⬇️ Télécharger

👉 **[Télécharger Bouclier PC (dernière version)](https://github.com/minutemade06-arch/BouclierPC/releases/latest)**

Ouvrez la page, puis cliquez sur **Installer_BouclierPC_2027.exe**.

### ⚠️ Message « Windows a protégé votre ordinateur »

Bouclier PC est un logiciel gratuit, fait par un développeur indépendant (Julien Apinsa). Il n'a pas encore de certificat de signature, qui est payant, et Windows affiche donc cet avertissement au premier lancement. C'est normal. Pour continuer :

1. Cliquez sur **Informations complémentaires**.
2. Cliquez sur **Exécuter quand même**.

Téléchargez Bouclier PC **uniquement depuis cette page**. Une copie trouvée ailleurs a pu être modifiée.

## ✨ Fonctions

- **Analyse antivirus** avec le moteur ClamAV, et quarantaine des fichiers dangereux
- **Protection web** : DNS protecteur (Quad9, Cloudflare, AdGuard) et liste de sites dangereux bloqués
- **Contrôle parental** : blocage des sites pour adultes et recherche sécurisée forcée sur Google, Bing, YouTube et DuckDuckGo, avec une liste de sites que vous autorisez
- **Blocage des publicités** avec AdGuard Famille
- **Anti-arnaque** : alerte quand un programme de prise de contrôle à distance démarre, et protection contre les faux CAPTCHA
- **Vérification** des sites marchands, des messages suspects et des adresses e-mail piratées
- **VPN** WireGuard, avec vos propres fichiers de configuration
- **Nettoyage, démarrage, mémoire et réparation** de Windows

## 💻 Configuration requise

- Windows 10 ou Windows 11 (64 bits)
- Droits administrateur : nécessaires pour régler le DNS, le pare-feu et le contrôle parental

## 🔒 Confidentialité

Bouclier PC **ne collecte aucune donnée personnelle** et n'envoie rien à son développeur. Il n'y a ni compte, ni publicité, ni statistiques d'utilisation.

Certaines fonctions contactent des services extérieurs, **seulement quand vous les utilisez** :

| Fonction | Ce qui est envoyé | À qui |
|---|---|---|
| Protection web / contrôle parental | Les noms des sites que vous visitez (demandes DNS) | Le DNS que vous choisissez : Quad9, Cloudflare ou AdGuard |
| Liste de blocage | Rien : la liste est téléchargée | GitHub (liste StevenBlack) |
| Vérifier une adresse e-mail | L'adresse e-mail vérifiée | XposedOrNot |
| Vérifier un mot de passe | Seulement les 5 premiers caractères d'une empreinte du mot de passe, jamais le mot de passe lui-même | Have I Been Pwned |
| Vérifier un site marchand | Le nom du site vérifié | rdap.org |
| VPN / « Vérifier mon IP » | Votre adresse IP (visible par tout site) | ipinfo.io et ipify.org |
| Mise à jour de l'antivirus | Rien de personnel | Serveurs officiels de ClamAV |

Le bouton **« Signaler un problème »** crée seulement un fichier `Rapport_BouclierPC.txt` sur votre Bureau. Rien n'est envoyé automatiquement : c'est vous qui décidez de le transmettre.

Vos réglages et le journal restent sur votre PC, dans `%LOCALAPPDATA%\BouclierPC`. Ils sont supprimés à la désinstallation.

## ⚖️ Avertissement

Bouclier PC est fourni **gratuitement, « tel quel », sans aucune garantie**. Aucun logiciel de sécurité ne protège à 100 %. Gardez Windows à jour, et laissez Microsoft Defender actif. Bouclier PC modifie des réglages de Windows (DNS, fichier `hosts`, stratégies des navigateurs). Il les remet comme avant quand vous le désactivez ou le désinstallez. L'auteur ne peut être tenu responsable des dommages liés à son utilisation.

## 📜 Licences des composants utilisés

Bouclier PC utilise ces logiciels libres, que nous remercions :

- **Python** : licence PSF
- **PyInstaller** : GPL 2.0, avec l'exception qui autorise la diffusion des programmes créés
- **pystray** : LGPL 3.0
- **Pillow** : licence MIT-CMU (HPND)
- **zxing-cpp** : Apache 2.0
- **segno** : BSD 3-Clause
- **Liste de blocage StevenBlack/hosts** : MIT
- **ClamAV** (installé séparément, si vous le choisissez) : GPL 2.0
- **WireGuard** (installé séparément, si vous le choisissez) : GPL 2.0 / MIT

Les marques citées (Windows, Google, Cloudflare, AdGuard, Quad9…) appartiennent à leurs propriétaires respectifs.

## 👤 Auteur

Bouclier PC est développé par **Julien Apinsa**.

## 📬 Contact

Une question ou un problème ? Écrivez à **bouclierpc@outlook.fr**. Pensez à joindre le fichier `Rapport_BouclierPC.txt` (bouton « Signaler un problème » en bas à gauche de l'application).

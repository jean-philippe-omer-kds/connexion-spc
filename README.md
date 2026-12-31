# Générateur de fichier SPC

Programme Windows de Koesio Data Solutions qui crée et teste les fichiers de connexion `.spc` aux bases Sage 100 SPC (SQL Azure).

## Fonctions

- Sélectionner un fichier `.spc` et tester la connexion.
- Contrôler la base en affichant ses 10 premiers clients et fournisseurs actifs.
- Créer un fichier `.spc` : le mot de passe y est chiffré.
- Recherche des mises à jour à l'ouverture du programme.

## Informations à renseigner

| Champ | Obligatoire |
|---|---|
| Instance Azure (serveur SQL) | Oui |
| Base SQL | Oui |
| Nom de la société dans Sage | Oui |
| Sage ID (adresse mail) | **Non, facultatif** |
| Login SQL Azure | Oui |
| Mot de passe SQL Azure | Oui |

Le Sage ID ne sert ni à la connexion à la base, ni au test. Renseignez-le si le programme à connecter le demande.

L'adresse Internet du poste doit être autorisée dans le portail client Sage.

## Installation

1. Ouvrez la page [Releases](https://github.com/jean-philippe-omer-kds/connexion-spc/releases/latest).
2. Téléchargez `GenerateurFichierSPC.exe` et placez-le dans le dossier de votre choix.
3. Lancez-le. Aucune autre installation n'est nécessaire (Windows 64 bits).

Ne déposez jamais de fichier `.spc` sur ce dépôt et ne le remettez qu'aux personnes autorisées à se connecter à la base.

## Mise à jour

Quand une nouvelle version est publiée, un bandeau s'affiche à l'ouverture du programme. Cliquez sur « Installer la mise à jour ».

Le fichier `version.json` joint à chaque version sert à cette recherche. Il n'est pas à télécharger.
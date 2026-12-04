## Veldra Upload 2.0.0 — édition de test

- Thèmes clair et sombre, réglages repliables et panneau de détails redimensionnable.
- Annulation de l’analyse et de la vérification du seed, y compris via SFTP.
- Reconnaissance des fichiers de remplissage des torrents hybrides v1/v2.
- Découpage automatique des packs de séries, avec confirmation par TMDB lorsque disponible et choix manuel.
- Aperçu du titre, de la description et des données techniques, avec correction des attributs.
- Validation renforcée des torrents et des connexions qBittorrent.

## Téléchargement

| Système | Fichier |
|---|---|
| Windows 10/11 (64 bits) | `veldra-upload-windows-x86_64.exe` |
| Linux (64 bits) | `veldra-upload-linux-x86_64` |

Aucune installation : téléchargez le fichier, placez à côté un `config.json`
(copie de `config.example.json`), puis :

- **double-clic** : ouvre la fenêtre de prévisualisation (aucun envoi) ;
- **en ligne de commande** : `veldra-upload --dir DOSSIER` simule, `--envoyer`
  publie après confirmation.

Sous Linux, rendez le fichier exécutable : `chmod +x veldra-upload-linux-x86_64`.

Les empreintes SHA-256 sont dans `SHA256SUMS.txt`.

Voir le README du dépôt pour le mode d'emploi complet.

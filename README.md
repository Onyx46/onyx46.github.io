# Portfolio · Nicola Strohm

**Site en ligne : [nicola-strohm.fr](https://nicola-strohm.fr)**

Portfolio d'un étudiant en **BTS SIO option SISR** (Solutions d'Infrastructure, Systèmes et Réseaux)
à la recherche d'une alternance en administration systèmes et réseaux.

## Projets présentés

- **Homelab** : serveur Proxmox VE sur une Dell Precision 5820 de récupération, cloud personnel
  Nextcloud, VPN WireGuard, sauvegardes nocturnes avec alertes, miroir ZFS testé en laboratoire.
- **Matériel** : montage de PC sur mesure, transformation d'un iMac de 2009 en écran 1440p,
  réparation et reconditionnement de consoles.
- **SkylandCollec** : application Android (Kotlin) de suivi de collection, avec association NFC.

## Choix techniques

- **HTML, CSS et JavaScript, sans framework ni dépendance** : un site léger, rapide et lisible.
- **Animations au défilement** avec `IntersectionObserver` et des propriétés animées par la carte
  graphique (`transform`, `opacity`), désactivées si le visiteur a réduit les animations sur son appareil.
- **Performance** : images WebP dimensionnées à leur taille d'affichage, chargement différé,
  police hébergée localement. Score Lighthouse mobile : 97/100 en performance
- **Accessibilité** : textes alternatifs, navigation au clavier, contrastes, structure sémantique.
- **Confidentialité** : aucune ressource tierce chargée, aucun traceur.

## Structure

```
├── index.html          # contenu et structure de la page
├── css/style.css       # mise en forme et animations
├── js/main.js          # interactions
└── assets/
    ├── cv/             # CV au format PDF
    ├── docs/           # procédures techniques
    ├── fonts/          # police Inter (licence OFL)
    └── img/            # images WebP (homelab, matériel, application)
```

## Lancer le site en local

```bash
python -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Crédits

- Police [Inter](https://rsms.me/inter/) de Rasmus Andersson, sous licence SIL Open Font License 1.1.
- Site conçu et développé avec l'assistance de l'IA.

## Contact

Nicola Strohm · [LinkedIn](https://www.linkedin.com/in/nicola-strohm-245bb6337)

© 2026 Nicola Strohm. Les textes, photos et documents de ce dépôt ne sont pas réutilisables sans autorisation.

# Cap Reprise

**Prévisions de planche à voile sur 10 jours pour La Bassine (Guidel-Plage), Kerguelen (Ploemeur) et la Petite Mer de Gâvres.**

Site en ligne : **https://nadico56520.github.io/cap-reprise/**

## Fonctionnalités

- 10 jours de fenêtres autour de la pleine mer (**PM ± 2 h**), heure de Paris.
- Trois spots comparés pour chaque créneau, avec **spot à privilégier**, notes par critère et bascule vers le détail du spot conseillé.
- Notes **Vent** (vent moyen + rafales), **Vagues**, **Coeff. de marée** et **Orientation** ; la note globale retient la plus mauvaise.
- Rafales maximales mises en avant, avec **détail horaire** repliable de chaque fenêtre.
- **Orientation de la côte paramétrable** spot par spot (0–359°), conservée dans le navigateur.
- Conseils de reprise, méthode de calcul, états d'erreur et fonctionnement mobile.

## Sources de données

- **Météo, vent, rafales et vagues** : [Open-Meteo](https://open-meteo.com/) (modèles Météo-France MFWAM / SMOC via Copernicus Marine, ECMWF, NOAA). Aucune clé requise.
- **Marées** : [coefmaree.fr](https://coefmaree.fr/api/) — « Données IFREMER/PREVIMER (CC-BY) · marégraphes SHOM/REFMAR ». Aucune clé requise.
- **Polices** : Google Fonts (Fraunces, Manrope).

Les prévisions sont approximatives et ne remplacent pas l'observation sur place, les consignes de sécurité ni l'avis de professionnels. La décision de sortir reste celle de l'utilisateur.

## Structure

Le site tient dans un seul fichier : [`index.html`](index.html).

```powershell
# Ouverture locale
python -m http.server 8000 --directory .
# http://localhost:8000
```

## Déploiement

Le site est un fichier statique hébergé gratuitement sur **GitHub Pages** (branche `main`, racine du dépôt). Toute modification de `index.html` poussée sur `main` est publiée automatiquement.

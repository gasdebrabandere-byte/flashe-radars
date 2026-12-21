# flashe-radars

Base des radars fixes et tronçons en Belgique, mise à jour chaque semaine (dimanche soir) pour l'app Flashé ?

- `radars-be.json` : radars fixes et radars tronçons, avec pour chacun ses sources (`sources`) et un niveau de confiance (`confidence`) :
  - `confirme` : signalé par au moins deux sources (OpenStreetMap et une source officielle) ;
  - `osm` : OpenStreetMap seul ;
  - `officiel` : source officielle seule (absent d'OpenStreetMap).
- `fuel-prices.json` : prix maximums officiels des carburants (SPF Économie).

Fusion : un radar à moins de 50 m d'un autre, sur la même route, est le même radar ; la position et la limite officielles priment. Si une source est indisponible, sa dernière version connue est conservée (`sources[].fresh = false`).

## Sources et licences

| Source | Contenu | Licence |
|---|---|---|
| © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright) | Radars fixes, tronçons, tracés, limites de vitesse | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| [Bruxelles Mobilité](https://data-mobility.irisnet.be) (couches WFS `bm_security:speedcameras`, `speedcameras_municipal`, `controletrajet`) | Radars fixes régionaux et communaux, contrôles trajets à Bruxelles | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

La base combinée est une base dérivée d'OpenStreetMap : elle est distribuée sous licence **ODbL 1.0** (attribution « © contributeurs OpenStreetMap », partage aux mêmes conditions).

Estimation indicative : seul un avis officiel fait foi.

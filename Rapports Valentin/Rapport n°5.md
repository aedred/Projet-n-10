## Rapport n° 5 — 04/12/2026 

### 1. Impressions 3D 

Durant cette semaine, j'ai lancé les impressions 3D des pièces modélisées la semaine dernière (la durée totale des impressions est d'environ 30 heures).
Les deux premières impressions correspondent au socle qui se fixera aux flotteurs du catamaran.

Photo

J'ai néanmoins remarqué une erreur concernant le trou de passage des vis, réalisé avec un diamètre de 1 cm, ce qui est inadapté, je l'ai donc changé pour mettre 6mm.
La dernière impression, correspondant au socle destiné à loger les différents composants (tels que la carte Raspberry Pi 5 et la batterie), a en revanche échoué : l'imprimante 3D s'est complètement décalée au cours du processus.

Photo

Cette erreur d'impression me permet donc de réimprimer la pièces avec le nouveau   diamètre de trou de passage de visse 
### Découverte de la carte Raspberry PI5

Il a fallu réinstaller l'OS sur la carte SD de la Raspberry Pi. Ensuite, à l'aide d'un moniteur externe, j'ai pu adapter le code précédemment réalisé sur Raspberry Pi 3 pour la détection de bouteilles, puis réimporter toutes les bibliothèques nécessaires.

Photo

Grâce à cette expérimentation, j'ai pu constater que la Raspberry Pi 5 est nettement plus puissante que la version 3 : l'affichage des vidéos est plus fluide et le taux de détection des bouteilles est bien meilleur (moins d'oublis).

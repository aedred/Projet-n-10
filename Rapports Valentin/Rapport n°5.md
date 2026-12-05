## Rapport n° 5 — 04/12/2026 

### 1. Impressions 3D 

Durant cette semaine, j'ai lancé les impressions 3D des pièces modélisées la semaine dernière (la durée totale des impressions est d'environ 30 heures).
Les deux premières impressions correspondent au socle qui se fixera aux flotteurs du catamaran.

<img width="2048" height="1536" alt="IMG_3039" src="https://github.com/user-attachments/assets/75f572fc-a3a5-42aa-bcef-cd9ee4a24e42" />
<img width="2048" height="1536" alt="IMG_3040" src="https://github.com/user-attachments/assets/2dd12da4-ffb9-41ea-ad72-d231a6ad78d0" />


J'ai néanmoins remarqué une erreur concernant le trou de passage des vis, réalisé avec un diamètre de 1 cm, ce qui est inadapté, je l'ai donc changé pour mettre 6mm.
La dernière impression, correspondant au socle destiné à loger les différents composants (tels que la carte Raspberry Pi 5 et la batterie), a en revanche échoué : l'imprimante 3D s'est complètement décalée au cours du processus.

<img width="2048" height="1536" alt="IMG_3041" src="https://github.com/user-attachments/assets/351d9ea3-16bd-4674-a096-32366267f0c2" />


Cette erreur d'impression me permet donc de réimprimer la pièces avec le nouveau   diamètre de trou de passage de visse
De plus j'ai pu me rendre compte d'erreur de modélisations et d'alignement que je dois régler pour la bonne conception du châssis entier (alignement des trous pour la visse ainsi que la taille de la modélisation
### Découverte de la carte Raspberry PI5

Il a fallu réinstaller l'OS sur la carte SD de la Raspberry Pi. Ensuite, à l'aide d'un moniteur externe, j'ai pu adapter le code précédemment réalisé sur Raspberry Pi 3 pour la détection de bouteilles, puis réimporter toutes les bibliothèques nécessaires.

Photo

Grâce à cette expérimentation, j'ai pu constater que la Raspberry Pi 5 est nettement plus puissante que la version 3 : l'affichage des vidéos est plus fluide et le taux de détection des bouteilles est bien meilleur (moins d'oublis).

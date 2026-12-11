## Rapport n°7

# Objectif du jour

  Se décider de manière définitive sur la méthode pour organiser le code.

  Après discussion avec M. Masson je pense abandonner l'idée d'utiliser ROS pour le robot: le système est apparemment trop complexe à prendre en main (du moins pour un 3A), je vais donc me pencher sur une architecture python modulaire.

# Architecture modulaire

  J'ai donc commencé à créer et réunir les différents codes. Ils s'organisent de la manière suivante:
  Pour la partie Raspberry:
  - Un fichier main lancé lors de la mise en route du robot appelle toutes les fonctions lorsque nécessaire,
  - config qui permet de stocker proprement les variables les plus importantes à connaître,
  - com_arduino  qui assure l'envoi d'informations de la raspberry à l'arduino,
  - camera qui gère la capture de l'image, se verra intégrer la partie I.A., compressera l'image à 70% pour faciliter son transfert à l'utilisateur et l'enverra finalement.

  Pour la partie Arduino j'ai codé les programmes suivants:
- Un premier programme arduino_mega qui s'occupe de gérer l'ensemble des sous-programme (tout comme le main sur la raspberry),
- Moteurs qui s'occupe de mettre ces derniers en marche et est codé de manière à le faire de manière progressive (pour éviter des pics de tension qui pourraient abîmer le circuit),
- Capteurs qui récupère les informations récoltées par les capteurs,
- Communication qui s'occupe de renvoyer les données à la raspberry.

## Rapport n°7

# Objectif du jour

  Se décider de manière définitive sur la méthode pour organiser le code.

  Je suis allé au club de robotique vendredi dernier pour me renseigner auprès de M. Rallo sur une manière d'accomplir cet objectif: j'ai été orienté vers un ROS qui semnlait. Après discussion avec M. Masson je pense abandonner l'idée d'utiliser ROS pour le robot: le système est apparemment trop complexe à prendre en main (du moins pour un 3A), je vais donc me pencher sur une architecture python modulaire, c'est-à-dire un ensemble de sous-programme dirigés par un seul programme qui les gère tous.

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

  Ceci fait je suis passé à la partie installation sur les cartes.

# Installation des codes et changement d'accès à la Raspberry

  Installer les codes sur les cartes n'était pas complexe: il suffisait de bien les regrouper dans deux fichiers (un pour chaque carte) et les transférer soit par l'IDE d'Arduino soit par clé USB pour Raspberry. A noter cependant que les sous-programmes de la carte Arduino devaient être crées spécifiquement dans le dossier du programme arduino_mega pour qu'ils soient correctement appelés.
  Une fois le code versé dans la Raspberry et l'Arduino j'ai décidé de trouver une alternative à notre moyen actuel pour accéder à la Raspberrry. En effet jusqu'ici nous devions passer soit par le terminal de l'ordinateur en connectant celui-ci et la carte sur le même réseau mais ce n'était pas pratique, une autre façon d'agir sur la carte a été d'y brancher un écran, un clavier et une souris mais ce n'est pas envisageable dans le futur.
    J'ai donc décidé de trouver un moyen d'accéder au bureau fourni par l'OS de Raspberry depuis mon ordinateur en utilisant un serveur VNC: Ainsi nous pourrons avoir accès au bureau de la Raspberry et lancer le programme main.py sans avoir a connecter le robot à un autre appareil. Pour ce faire j'ai utilisé un logiciel nommé TigerVNC et ai saisi l'adresse IP de la carte pour m'y brancher. J'ai renouvelé l'expérience en configurant la carte en mode Hotspot, ce qui nous rend indépendant d'un wifi commun aux deux appareils lors de l'utilisation du robot.

<img width="1903" height="1080" alt="639325953476792219" src="https://github.com/user-attachments/assets/6318da2b-c36f-4259-b4af-514a84d04025" />

<p align="center">Aperçu du bureau de la Raspberry Pi depuis TigerVNC</p>

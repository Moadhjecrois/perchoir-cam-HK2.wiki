# Perchoir-cam

Détecte les animaux qui se posent sur un perchoir grâce à une caméra (HUSKYLENS 2, webcam ou appareil photo en USB), les identifie avec **BioCLIP 2** et affiche leur nom en français, avec la date et l'heure, dans une page web en direct.

## Fonctionnement

1. Le script lit le flux vidéo de la caméra.
2. Il surveille une **zone fixe** autour du perchoir et détecte le mouvement.
3. Quand ça bouge, il recadre la zone et l'envoie à BioCLIP 2.
4. Si l'animal est reconnu, il cherche son nom français sur Wikidata et l'enregistre dans `resultats.csv`.
5. La page web affiche le flux, l'état de la caméra et l'historique.

Tout tourne en local sur ton PC. Internet sert seulement au premier téléchargement du modèle et à la recherche des noms français.

## Matériel

- Un PC (Windows, testé avec PowerShell).
- Une caméra :
  - **HUSKYLENS 2** (flux RTSP),
  - ou une **webcam** / un appareil photo qui se comporte comme une webcam USB.
- Un perchoir ou une mangeoire fixe devant la caméra.

## Installation

Il faut Python 3.10 ou plus récent (installé avec l'option « Add python.exe to PATH »).

## Brancher la caméra

### HUSKYLENS 2

1. Mets le firmware à jour si le menu « Video Streaming » n'apparaît pas.
2. Fais glisser l'écran jusqu'à **Video Streaming**, active **RTSP Streaming** et confirme.
3. Ouvre un modèle sur le HUSKYLENS 2 : le flux démarre quand un modèle est ouvert.
4. Dans `serveur.py`, règle l'adresse :
   - en USB (pilote RNDIS installé) : `rtsp://192.168.88.1:8554/live`
   - en Wi-Fi : l'adresse IP affichée sur l'écran, par exemple `rtsp://192.168.x.x:8554/live`

Tu peux tester l'adresse dans VLC avant de lancer le script.


La page s'ouvre sur http://localhost:5000.

## La page web

- Le flux de la caméra, avec le rectangle de la zone surveillée (vert = calme, rouge = mouvement).
- Deux boutons : **Analyser maintenant** et **Mettre en pause**.
- Le tableau des derniers animaux détectés (date, heure, nom).



## le SCV

- `resultats.csv` : les résulta



## autre info

- **BioCLIP 2** (Imageomics), licence MIT : https://huggingface.co/imageomics/bioclip-2
- **pybioclip**, licence MIT : https://github.com/Imageomics/pybioclip
- Noms français : **Wikidata**.
- Code de ce projet : licence MIT.
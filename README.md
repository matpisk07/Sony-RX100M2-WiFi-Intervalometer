# 📸 Intervallomètre WiFi pour Sony RX100

### 📝 Description du projet
Ce projet est une solution matérielle autonome pour contrôler les caméras Sony (testé sur RX100M2 uniquement) via WiFi, contournant les limitations de l'application mobile propriétaire.

Le développement s'est appuyé sur l'analyse de l'API officielle Sony ainsi que sur du reverse engineering. L'enjeu de ce projet a été de décrypter une documentation technique industrielle pour la rendre exploitable sur un simple microcontrôleur ESP32, tout en rendant l'interface facile à utiliser pour le photographe.

### 📚 Documentation Technique
Les documents officiels de l'API Sony utilisés pour ce projet sont inclus dans ce dépôt pour référence :
* **[Sony Camera Remote API - API Reference v2.40](docs/Sony%20Camera%20Remote%20API%20-%20API%20Reference%20v2.40.pdf)** : Détail des commandes JSON et des endpoints.
* **[Sony Camera Remote API Development Guide](docs/Sony%20Camera%20Remote%20API%20Development%20Guide.pdf)** : Guide de mise en œuvre du protocole.

### ⚙️ Implémentation Technique
* **Hardware :** Arduino Nano ESP32 (ESP32-S3) + Écran LCD 16x2.
* **Connectivité :** L'ESP32 crée un **Portail Captif** (Mode AP). L'utilisateur configure le timelapse via une page web **embarquée directement dans le firmware** (Hardcoded HTML), ce qui rend le déploiement simple et sans dépendance de fichiers externes.
* **Protocole :** Envoi de requêtes HTTP POST avec des payloads JSON (ex: `setShootMode`, `actTakePicture`) directement vers l'API de la caméra.
* **Fonctionnalité :** Calcul automatique de la durée totale et feedback en temps réel sur l'écran LCD.

### 🔌 Câblage (Pinout)

* **Écran LCD 16x2** :
    * **RS** -> Pin **D7**
    * **E (Enable)** -> Pin **D6**
    * **D4** -> Pin **D5**
    * **D5** -> Pin **D4**
    * **D6** -> Pin **D3**
    * **D7** -> Pin **D2**
    * *Note : Le contraste est géré par un potentiomètre 10kΩ relié à la broche V0 du LCD.*
* **Interface tactile** :
    * **Bouton de déclenchement** -> Pin **A0** (Simple fil utilisé avec la fonction `touchRead`).
* **Alimentation** : 
    * L'ensemble est alimenté via le port USB du Nano ESP32 (**VBUS** pour le 5V du LCD).

### 📺 Démo Vidéo
[▶️ Voir la démonstration vidéo sur YouTube](https://youtu.be/QnyCpHmKMt4)

### 📄 Licence
Ce projet est sous licence **GNU GPLv3**. Vous êtes libres d'utiliser, modifier et redistribuer ce logiciel, à condition de me créditer et de conserver la même licence libre pour les travaux dérivés.

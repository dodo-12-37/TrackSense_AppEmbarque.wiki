# Bluetooth

## Fonctionnement du Bluetooth Low Energy (BLE) (source : ChatGPT)

Le fonctionnement du Bluetooth BLE est basé sur une architecture client-serveur. Il y a deux rôles principaux dans cette architecture :

- Le matériel central (Central) : Il joue le rôle du client et est responsable d'initier et de contrôler les connexions avec les matériels BLE périphériques. Le matériel central est généralement un smartphone, une tablette ou un ordinateur.

- Le matériel périphérique (Peripheral) : Il joue le rôle du serveur et offre des services et des caractéristiques qui peuvent être utilisés par le matériel central. Les matériel périphériques peuvent être des capteurs, des montres connectées, des trackers de fitness, des thermomètres, etc.

Le processus de communication entre un matériel central et un matériel périphérique BLE comprend les étapes suivantes :

1. Découverte : Le matériel central commence par scanner les environs à la recherche de matériels BLE à proximité. Lorsqu'il détecte un matériel périphérique, il récupère des informations telles que son nom, son identifiant unique (adresse MAC) et les services qu'il offre.

2. Connexion : Une fois que le matériel central a identifié le matériel périphérique avec lequel il souhaite communiquer, il établit une connexion avec celui-ci. Cette connexion est généralement initiée par le matériel central.

3. Services et caractéristiques : Une fois la connexion établie, le matériel central explore les services et les caractéristiques offerts par le matériel périphérique. Les services sont des ensembles de fonctionnalités logiques, tandis que les caractéristiques sont des unités de données spécifiques qui peuvent être lues, écrites ou notifiées.

4. Échange de données : Le matériel central peut interagir avec les caractéristiques du matériel périphérique en lisant ou en écrivant des données. Ces données peuvent représenter des mesures de capteurs, des commandes à exécuter, des informations d'état, etc.

5. Interaction Client-Serveur : Le dispositif central peut agir en tant que client, demandant des données au périphérique (par exemple, en lisant une valeur de fréquence cardiaque) ou en configurant le périphérique (par exemple, en définissant des préférences de notification). Le périphérique agit en tant que serveur, répondant à ces demandes.

6. Modes de Transmission des Données :

   - Notification : Le périphérique peut envoyer des mises à jour de données au central sans que ce dernier le demande explicitement. C'est utile pour des données en temps réel telles que les lectures de capteurs.
   - Indication : Similaire aux notifications, mais le périphérique attend un accusé de réception du central après avoir envoyé une mise à jour.
   - Lecture/Écriture : Le central peut lire des données depuis les caractéristiques ou écrire des données selon les besoins.

7. Déconnexion : Lorsque la communication entre les matériels central et périphérique n'est plus nécessaire, le matériel central peut se déconnecter du matériel périphérique.

## Architecture du serveur sur un EPS32

![Principe](./Images/GATT_BLE.jpeg)

[Source de l'image](https://randomnerdtutorials.com/esp32-bluetooth-low-energy-ble-arduino-ide/)

Un serveur BLE sur un ESP est composé comme l'indique l'image ci-dessus. 
- Le profil est l'ensemble des services qu'offre l'ESP. 
- Un service est généralement lié à un capteur (ex: BME280). Chaque service doit avoir un identifiant unique.
- Les caractéristiques sont liées à chaque valeur que fourni le capteur (ex: température, pression, humidité). Chaque caractéristique doit avoir un identifiant unique.
- Chaque caractéristique est composée de propriétés, d'une valeur et d'une description :
    - Les propriétés peuvent-être : lecture (le client peut lire la valeur), écriture (le client peut modifier la valeur) et la notification (le serveur envoie la valeur).
    - La valeur de type `String` en écriture et `std::string` en lecture (sur l'ESP). La taille maximale de la valeur de la caractéristique est de 512 octets (soit 512 caractères).
    - La description doit avoir un identifiant unique. C'est une `String` qui sera simplement affichée pour décrire la valeur.

L'ESP va faire de la publicité de son Profil pour être visible par les clients. Lorsqu'un client est connecté, il arrête de faire de la publicité. 

## Numéros assigmés

Il y a des normes utilisées concernant des UUID pour l'apparence, les services, les caractéristiques et les descripteurs. L’ensemble des numéros assignés sont disponibles [sur le site officiel](https://www.bluetooth.com/specifications/assigned-numbers/).

Par exemple le niveau de batterie du matériel périphérique est reconnu partout, il faut définir les UUID suivant :
- service : `0x180F`
- caractéristique : `0x2A19`
- descripteur : `0x2901`

Par exemple, pour définir que le serveur soit une souris, il faut définir l'apparence avec l'UUID  `0x03C2`.

## Références utiles :
- [Raspberryme : Serveur et client ESP32 BLE (Bluetooth Low Energy)](https://www.raspberryme.com/serveur-et-client-esp32-ble-bluetooth-low-energy/)
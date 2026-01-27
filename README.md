# PoolSensors_ESP32
Code source de l'ESP32 pour un projet de piscine connectée

# Dépendences :
  - Cloudchip IoT
  - WiFi (nativement inclu)
  - Arduino_ESP32_OTA

# Ce que le code permet :
Le code arduino présenté permet la récupération de métriques acquises via des capteurs (pH, température) directement soudés sur la cart ESP32. Nous avons utilisé pour ce projet le model WROOM32, il est possible que des dépendences supplémentaires soient nécessaire en cas de changement.


# Comment l'utiliser :
Remplacer dans les codes les champs à compléter :
  - SSID: nom du réseau WiFi sur lequel se connecter
  - WPASS: mot de passe nécessaire à la connection au wifi
  - ADDR: Adresse ipv4 ou nom de domaine sur lequel le client MQTT doit se connecter
  - PORT: Port sur lequel le service MQTT est accessible
  - TOPIC: topic avec lequel le client MQTT intéragira
  - MQTTID: identifiant du service MQTT accessible
    
Le fichier Firmware_ESP32.ino est codé en arduino et nécessite une compilation pour être exécuté.






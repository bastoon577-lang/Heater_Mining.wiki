L'obtention des paramètres peut être effectué par l’intermédiaire de la [plateforme Tuya IoT Cloud](https://www.tuya.com/)

*******
Table des matières
 1. [Associer les appareils sur l'application SmartPhone Tuya](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#associer-les-appareils-sur-lapplication-smartphone-tuya)
 2. [Créer un compte Tuya Cloud](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#cr%C3%A9er-un-compte-tuya-cloud)
 3. [Lier l'application à Tuya Cloud](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#lier-lapplication-%C3%A0-tuya-cloud)
 4. [Lier l'application à Tuya](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#lier-lapplication-%C3%A0-tuya)
 5. [Récupérer les informations](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#r%C3%A9cup%C3%A9rer-les-informations)
*******

## Associer les appareils sur l'application SmartPhone Tuya
1. Installer l'application Tuya sur votre SmartPhone, tablette ou autre,
2. Associer le thermostat BEOK à Tuya en suivante la [procédure](https://www.beok-controls.com/Content/upload/pdf/202334945/rb16bed68-f48c-4dd8-8ff3-340930f6901c.pdf).

## Créer un compte Tuya Cloud
Procéder à la création d'un compte sur [Tuya IoT Cloud](https://www.tuya.com/), puis s'y connecter.

## Lier l'application à Tuya Cloud
Dans le menu de gauche, aller dans : Cloud -> Project Management, puis cliquer sur Create Cloud Project:
 1. Donner un nom au projet (ex : Thermostat-Home)
 2. Dans l'onglet Industry, définir "Smart Home"
 3. Dans l'onglet Data Center, définir "Central Europe Data Center" (Ce paramètre est crucial pour être trouvé)
 4. Garder dans la table les API sélectionnées par défaut, en s'assurant que 'Smart Home Device System' soit bien sélectionné
 5. Valider.

## Lier l'application à Tuya
Il est maintenant nécessaire de lier Tuya Cloud au compte Tuya afin d'extraire les devices:
 1. Dans le projet fraichement créé, cliquer sur l'onglet Devices
 2. Cliquer sur le sous onglet Link Tuya App Account
 3. Cliquer sur Add App Account (Un QR-Code apparait à l'écran)

Par l'intermédiaire du SmartPhone:
 1. Ouvrir l'application Tuya
 2. Ouvrir l'onglet Profil puis l'outil de scan QR-Code
 3. Scanner le QR-Code
 4. Valider

## Récupérer les informations
Il est alors possible d'extraire les informations nécessaires.

### Le DEVICE_ID
 1. Cliquer sur l'onglet Devices,
 2. Cliquer sur le sous onglet All Devices

Le thermostat est alors visible, vous trouverez l'information DEVICE_ID qu'il sera nécessaire de copier.
<div align="center"><img width="1763" height="112" alt="4" src="https://github.com/user-attachments/assets/fc87ef1a-e45f-46d9-a2f0-9a490d6c4e90" /></div>

### La LOCAL_KEY
L'extraction de cette clé peut être effectué par l'intermédiaire de Tinytuya wizard que vous pouvez mettre en place par l’intermédiaire d'un environnement Python et des informations disponibles dans l'onglet Overview du projet Thermostat-Home.

<div align="center"><img width="961" height="525" alt="7" src="https://github.com/user-attachments/assets/b40d70c8-7357-4a89-9d0e-94b8977ce9c5" /></div>

 1. Installer un environnement Python
```
python -m venv venv
```
 2. Démarrer l'environnement
```
source venv/bin/activate
```
 3. Installer tinytuya par l'intermédiaire de pip
```
pip install tinytuya
```
 4. Générer la LOCAL_KEY par l'intermédiaire de l'utilitaire (avec le DPS mapping)
```
python -m tinytuya wizard -device-file device.json
```
L’exécution de l'utilitaire tinytuya wizard va alors demander quelques informations:
 1. L'API Key (ou Access ID)
 2. L'API Secret
 3. Le Device ID (extrait [juste avant](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat/#le-device_id))
 4. Region (eu pour Central Europe)

Puis fournit un fichier tinytuya.json muni de **l'information apiDeviceID qui est la LOCAL_KEY qui nous intéresse**.

### Les DP Name

Nous avons profité de la commande précédente `-device-file` de l'utilitaire `tinytuya` pour en extraire le fichier `device.json`.
Vous trouverez dans ce fichier le mapping DPS qui nous intéresse pour la [configuration du rc.local](https://github.com/bastoon577-lang/Heater_Mining/wiki/Interractions-avec-le-script-de-monitoring#param%C3%A9trage-du-monitoring).


#### Auteur : *Sébastien DALIGAULT*. 
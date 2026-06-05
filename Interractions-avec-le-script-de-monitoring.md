
Afin d'éviter tous risques d'attaques sur le service SSH, j'ai souhaité le laissé fermé et permettre la Configuration / Visualisation du Monitoring accessible par l'intermédiaire de l'application WEB intégrée sur le Mineur.

# Paramétrage du Monitoring

> ⚠️ **Le renseignement du rc.local est primordial**
>
> Le paramétrage du Monitoring doit être effectué par la modification du fichier `rc.local`, accessible par l'interface WEB du Mineur suivant:

<div align="center"><img width="1500" height="500" alt="RcLocal" src="https://github.com/user-attachments/assets/44b4a6aa-a5cf-4073-bdf4-887ad21cc815" /></div>

Par le renseignement des variables:
| Variable | Valeur | Remarque | 
| :--- | :--- | :--- |
| **DEVICE_ID** | La valeur de DEVICE_ID [Wiki](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-le-DEVICE_ID-et-la-LOCAL_KEY) | Permettre la communication avec le Thermostat|
| **DEVICE_IP** | L'Adresse IP du thermostat sur le réseau LAN | Permettre la communication avec le Thermostat|
| **LOCAL_KEY** | La valeur de LOCAL_KEY [Wiki](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-le-DEVICE_ID-et-la-LOCAL_KEY) | Permettre la communication avec le Thermostat |
| **HYSTERESIS** | Une valeur  | Sensibilité du Thermostat (par défaut 0.5°C) |
| **DEVICE_VERSION** | La version du protocole Tuya  | Par défaut 3.5 |
| **PERIODICITY** | Période de scrutation du Thermostat | Par défaut 5s |

# Visualisation des Logs du Monitoring
Dans l'incapacité de créer un nouvel onglet de Logs, j'ai exploité le monitoring de bosminer_monitor. Les logs générés par le custom_monitor deviennent alors visible par l'étiquette "custom_monitor".
 
<div align="center"><img width="1500" height="500" alt="Logs" src="https://github.com/user-attachments/assets/7fc8cb44-9f80-4407-944b-b28bf1ce8f0c" /></div>

> ⚠️ **Au démarrage du Monitoring, les informations de configuration sont exposées**
>
> Veillez à ce que ces informations soient correctes !!!

Une liste non exhaustive de messages est présentée ci-dessous:
| Message | Remarque | 
| :--- | :--- |
| **Restart mining (Temp:'xx°C' vs Target:'yy°C')** | Le mineur reprend l'activité de minage (Chauffe) |
| **Stop mining (Temp:'xx°C' vs Target:'yy°C')** | Le mineur stop l'activité de minage (Arrête de chauffer) |
| **Stop mining cause thermostat state is OFF** | Le mineur stop l'activité de minage (Arrête de chauffer) |
| **Main loop : Thermostat connexion failed** | La communication avec le Thermostat à échouée |

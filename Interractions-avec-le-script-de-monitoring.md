
Afin d'éviter tous risques d'attaques sur le service SSH, j'ai souhaité le laissé fermé et permettre la Configuration / Visualisation du Monitoring accessible par l'intermédiaire de l'application WEB intégrée sur le Mineur.

# Paramétrage du Monitoring

> ⚠️ **Le renseignement du rc.local est primordial**
>
> Le paramétrage du Monitoring doit être effectué par la modification du fichier `rc.local`, accessible par l'interface WEB du Mineur suivant:

<div align="center"><img width="1500" height="500" alt="RcLocal" src="https://github.com/user-attachments/assets/44b4a6aa-a5cf-4073-bdf4-887ad21cc815" /></div>

> **Information**
>
>Le protocole Tuya utilise le **DPS (Data Point Status)** qui est un dictionnaire permettant d'attribuer un ID à une donnée (Par exemple : 1 = Power, 2 = Consigne, 3 = Température réelle)
 
Renseigner le `rc.local` des valeurs suivantes:
| Variable | Valeur | Remarque | 
| :--- | :--- | :--- |
| **DEVICE_VERSION** | La version du protocole Tuya  | Par défaut 3.5 |
| **DEVICE_ID** | La valeur de [DEVICE_ID](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#le-device_id) | Permettre la communication avec le Thermostat |
| **DEVICE_IP** | L'Adresse IP du thermostat sur le réseau LAN | Permettre la communication avec le Thermostat|
| **LOCAL_KEY** | La valeur de [LOCAL_KEY](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#la-local_key) | Permettre la communication avec le Thermostat |
| **HYSTERESIS_ID** | La valeur de l'[ID Hysteresis](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#les-dp-name) | Par défaut 101 |
| **TEMPERATURE_ID** | La valeur de l'[ID de température](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#les-dp-name) | Par défaut 3 |
| **TARGET_ID** | La valeur de l'[ID de température cible](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#les-dp-name) | Par défaut 2 |
| **STATE_ID** | La valeur de l'[ID de l'état](https://github.com/bastoon577-lang/Heater_Mining/wiki/Obtenir-les-informations-du-thermostat#les-dp-name) | Par défaut 1 |
| **PERIODICITY** | Période de scrutation du Thermostat | Par défaut 5s |

# Logs du Monitoring
Dans l'incapacité de créer un nouvel onglet de Logs, j'ai exploité le monitoring de bosminer_monitor. Les logs générés par le custom_monitor deviennent alors visibles par l'étiquette `custom_monitor`.
 
<div align="center"><img width="1500" height="500" alt="Logs" src="https://github.com/user-attachments/assets/7fc8cb44-9f80-4407-944b-b28bf1ce8f0c" /></div>

> ⚠️ **Au démarrage du Monitoring, les informations de configuration sont exposées**
>
> Veiller à ce que ces informations soient correctes pour que l'exploitation du thermostat soit effective !!!

Une liste non exhaustive de messages est présentée ci-dessous:
| Message | Remarque | 
| :--- | :--- |
| **Restart mining (Temp:'xx°C' vs Target:'yy°C')** | Le mineur reprend l'activité de minage (Chauffe) |
| **Stop mining (Temp:'xx°C' vs Target:'yy°C')** | Le mineur stop l'activité de minage (Arrête de chauffer) |
| **Stop mining cause thermostat state is OFF** | Le mineur stop l'activité de minage (Arrête de chauffer) |
| **Main loop : Thermostat connexion failed** | La communication avec le Thermostat à échouée |


#### Auteur : *Sébastien DALIGAULT*. 
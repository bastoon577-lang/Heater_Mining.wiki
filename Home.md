# Heater_Mining

Le projet Heater mining réside dans l’interconnexion d'un mineur de crypto-monnaie et d'un thermostat connecté pour permettre le chauffage de l'habitat sur le réseau Local Area Network (LAN) du foyer.

<div align="center"><img width="800" height="300" alt="Schéma_global" src="https://github.com/user-attachments/assets/9c0f9ee7-0cf2-4009-9c8e-e94505eed17c" /></div>

*******
Table des matières
 1. [Mes motivations](https://github.com/bastoon577-lang/Heater_Mining/wiki#mes-motivations)
 2. [Choix du matériel](https://github.com/bastoon577-lang/Heater_Mining/wiki#choix-du-mat%C3%A9riel)
 3. [Principe de fonctionnement](https://github.com/bastoon577-lang/Heater_Mining/wiki#principe-de-fonctionnement)
*******

## Mes motivations
J'ai souhaité dérisquer une solution permettant de chauffer l'habitat au travers d'un mineur de crypto-monnaie et d'un thermostat connecté me permettant de vérifier si la solution était possible.

## Choix du matériel

### Un mineur
Étant devenue peu onéreux, mon choix s'est porté sur un mineur S9 de la marque Antminer.
Ce mineur est capable d'opérer à un hashrate de 14.5 TH/s par l'absorption d'une puissance de 1450W.

<div align="center"><img width="400" height="281" alt="MINER" src="https://github.com/user-attachments/assets/eaf859bc-be6f-41de-b434-044f8a70f20a" /></div> 

Construit autour d'une carte de contrôle caractérisée ci-dessous, celle ci à pour objectif d'orchestrer à la fois le système d'exploitation embarqué mais aussi la communication de bas niveau avec les cartes de hachage.

| Composant | Spécification Technique | Rôle & Description |
| :--- | :--- | :--- |
| **SoC (CPU + FPGA)** | **Xilinx Zynq-7000 (XC7Z010)** | Architecture hybride combinant un CPU **Dual-Core ARM Cortex-A9** (cadencé jusqu'à 667/800 MHz) et un tissu FPGA **Artix-7** (28k cellules logiques). Le FPGA gère l'interfaçage matériel et la distribution des tâches de calcul aux puces ASIC, tandis que l'ARM fait tourner l'OS. |
| **Mémoire RAM** | **512 Mo DDR3** *(256 Mo sur certaines révisions)* | Généralement configurée sur un bus 32-bit (via deux puces Samsung ou Micron). Cette mémoire soutient l'interface Web, le démon réseau et l'exécution du logiciel de minage (`cgminer` ou `bmminer`). |
| **Stockage Flash** | **128 Mo à 256 Mo NAND Flash** | Mémoire non volatile accueillant le micrologiciel (*Firmware*). Elle permet le stockage du système de fichiers racine (RootFS) d'origine ou de distributions alternatives (*Braiins OS, HiveOS, Vnish*). |
| **Contrôleur Réseau** | **PHY Ethernet 10/100 Mbps** | Piloté par un émetteur-récepteur dédié (ex: Realtek RTL8211E). Assure une liaison stable et à faible latence avec les pools de minage via le protocole Stratum. |
| **Extension Externe** | **Lecteur de carte MicroSD** | Interface essentielle pour le débricage (*unbrick*), la réinitialisation matérielle ou le chargement d'un OS alternatif directement depuis un support amovible. |

### Un thermostat connecté

Je n'ai pas été chercher bien loin concernant le thermostat connecté; mes motivations on portées sur le design, le prix et sur sa capacité de connexion au travers du [protocole TUYA](https://www.qub.nl/fr/faq/conditions/quest-ce-que-tuya/). En effet, ne souhaitant pas réimplémenter toute la logique d'asservissement de température (plages horaires, températures, etc.), je voulais utiliser une solution intelligente et connectée me permettant de me concentrer uniquement sur la logique de pilotage du Mineur.

<div align="center"><img width="373" height="350" alt="BEOK" src="https://github.com/user-attachments/assets/b9a3ec05-9c82-43ce-89a8-550b56d79742" /></div>

### Une carte MicroSD (avec adaptateur)

J'utilise une carte Micro SD et de son adaptateur SD constituant la mémoire principale du système.

> ⚠️ **Taille minimum de 2Gb**
>
> Modifiant l'image principale de BraiinOS, j'ai porté la taille de l'image autour de 1.9Gb pour permettre [l'intégration logiciel en tenant compte des contraintes mémoires](https://github.com/bastoon577-lang/Heater_Mining/wiki/Contraintes-m%C3%A9moire).

<div align="center"><img width="363" height="230" alt="SD" src="https://github.com/user-attachments/assets/b6eb13b9-e12d-4a3e-95de-c5bacb93d85f" /></div>

## Principe de fonctionnement

Souhaitant :
1. Effectuer le pilotage du mineur au travers du réseau TCP/IP (Pas de ON/OFF électrique avec le relais intégré au thermostat),
2. Ne pas être intrusif vis à vis du thermostat (Pas de modification logiciel sur celui-ci).

Je me suis dirigé vers une solution annexe où : 
`CE N'EST PAS LE THERMOSTAT QUI PILOTE LE MINEUR, MAIS, LE MINEUR QUI ECOUTE LE THERMOSTAT AU TRAVERS DU PROTOCOLE TUYA (TCP/IP) SUR LE LAN.`

Cette stratégie permet de bénéficier de toutes les fonctionnalités du protocole TUYA avec le thermostat connecté au travers du Cloud TUYA (Paramétrages, Marche / Arrêt, etc.) (hors du LAN représenté par le trafic IP bleu), mais aussi, de garantir le fonctionnel du chauffage (dans le LAN, représenté par le trafic IP rouge).

<div align="center"><img width="949" height="640" alt="TUYA" src="https://github.com/user-attachments/assets/c9dba543-e03b-4746-bf70-fbc51c18c5a5" /></div>

Le mécanisme de communication entre le mineur et le thermostat utilise un protocole sécurisé sur le port 6668 basé sur de l'**AES-GCM (Gaulois/Counter Mode)** qui n'est pas un simple chiffrement mais qui intègre une vérification d'intégrité couteuse en puissance de calculs et devant être traité efficacement par le CPU du Mineur, imposant par conséquent des [contraintes mémoire expliquées dans le Wiki](https://github.com/bastoon577-lang/Heater_Mining/wiki/Contraintes-m%C3%A9moire)

#### Auteur : *Sébastien DALIGAULT*. 




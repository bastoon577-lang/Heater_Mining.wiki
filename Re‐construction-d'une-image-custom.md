# Préparer l'environnement

Cloner le repo :
```
git clone https://github.com/bastoon577-lang/Heater_Mining.git
cd Heater_Mining
```

# Générer l'image BraiinOS Custom

Télécharger l'image officielle :
```
wget https://feeds.braiins-os.com/22.08.1/braiins-os_am1-s9_sd_2022-09-27-0-26ba61b9-22.08.1-plus.img
```

Générer l'image **BraiinOS Custom** en suivant la [procédure suivante](https://github.com/bastoon577-lang/Heater_Mining/wiki/Contraintes-m%C3%A9moire#g%C3%A9n%C3%A9ration-par-extension-de-braiinos-custom).

Flasher la carte SD de l'image custom avec [Rufus](https://rufus.ie/fr/).

# Préparer le Mineur

En effectuant les manipulations suivantes :
 1. Effectuer la manipulation de boot SD sur le mineur en suivant [cette procédure](https://academy.braiins.com/en/braiins-os/installation/install/#install-braiins-os-on-s9-s9i-s9j).
 2. Insérer la carte SD dans le Mineur.
 3. Le mettre sous tension.

# Intégration logicielle

Activer le service SSH sur le Mineur au travers de l'interface WEB :
 * Dans l'interface principale (System -> Status).
 * Dans l'interface secondaire (System -> Administration -> SSH Access).

Se connecter au mineur en SSH :
```
ssh root@<IP-ADDRESS>
```

Créer le dossier `custom_monitor` dans `/usr/bin`:
```
mkdir /usr/bin/custom_monitor
```

Puis fermer la connexion SSH:
```
exit
```

Envoyer le script `/custom_monitor` au travers de la commande `scp` sur le Mineur :
```
scp custom_monitor/* root@<IP-ADDRESS>:/usr/bin/custom_monitor
```

Désactiver par sécurité le service SSH sur le Mineur au travers de l'interface WEB :
 * Dans l'interface principale (System -> Status).
 * Dans l'interface secondaire (System -> Administration -> SSH Access).


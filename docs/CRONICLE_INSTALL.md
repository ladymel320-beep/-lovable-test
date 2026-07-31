# Installer Cronicle (planificateur de tâches)

[Cronicle](https://cronicle.net/) est un remplaçant de cron, open source (licence MIT),
avec une interface web pour créer, planifier et suivre des tâches. Cette procédure a été
testée avec Cronicle 0.9.125 sous Linux avec Node.js 22.

## Prérequis

- Un serveur Linux toujours allumé (VPS chez OVH, Scaleway, Hetzner, etc.)
- Node.js version 16 ou plus récente (`node --version` pour vérifier)
- Un accès root (ou `sudo`)

## Installation (méthode officielle, en root)

```sh
curl -s https://raw.githubusercontent.com/jhuckaby/Cronicle/master/bin/install.js | node
/opt/cronicle/bin/control.sh setup
/opt/cronicle/bin/control.sh start
```

## Installation depuis les sources (si l'installateur échoue)

```sh
git clone --depth 1 https://github.com/jhuckaby/Cronicle.git /opt/cronicle
cd /opt/cronicle
npm install
node bin/build.js dist
/opt/cronicle/bin/control.sh setup
/opt/cronicle/bin/control.sh start
```

## Première connexion

- Interface web : `http://ADRESSE_DU_SERVEUR:3012/`
- Identifiants par défaut : `admin` / `admin`
- **Changer le mot de passe immédiatement** (onglet « My Account »),
  surtout si le port 3012 est accessible depuis Internet.

## Créer une tâche

1. Onglet **Schedule** → bouton **Add Event…**
2. Choisir le plugin **Shell Script** et coller son script
3. Régler la fréquence dans la section **Timing** (fuseau `Europe/Paris` disponible)
4. Le bouton **Run** permet de lancer la tâche à la demande ;
   **History** montre les exécutions passées avec la sortie complète de chaque job

## Commandes utiles

```sh
/opt/cronicle/bin/control.sh status    # état du service
/opt/cronicle/bin/control.sh restart   # redémarrage
/opt/cronicle/bin/control.sh stop      # arrêt
```

Les données (tâches, historique, comptes) sont stockées en JSON dans
`/opt/cronicle/data/` — aucune base de données à installer.

## Conseils pour la production

- Mettre Cronicle derrière un reverse proxy Nginx avec HTTPS
  ([guide 4sysops](https://4sysops.com/archives/install-cronicle-task-scheduler-with-nginx-proxy/))
- Configurer les notifications e-mail dans `/opt/cronicle/conf/config.json`
  (clés `mail_options` et `email_from`) pour être prévenue en cas d'échec d'un job
- Documentation complète : <https://github.com/jhuckaby/Cronicle/tree/master/docs>

## Installation de la Base de donnée

N'importe quelle base de donnée de type couchdb peut-être utiliser.

Pour plus de simplicité, on peut utiliser [pouchdb-server](https://github.com/pouchdb/pouchdb-server) qui s'installe facilement avec npm.

### 1) Installation avec pouchdb-server

```
npm install -g pouchdb-server
mkdir /un/dossier/ou/sont/stocke/les/fichiers && cd !$
pouchdb-server -o 0.0.0.0
```

Le serveur est disponible à l'adresse http://VOTRE_IP:5984

Il faut penser à désactiver le party mode en créant l'utilisateur admin. 

Autre méthode avec docker

### 2) Installation avec docker

```
docker run -d \
    --name couchdb \
    -p 5984:5984 \
    -e COUCHDB_USERNAME=admin \
    -e COUCHDB_PASSWORD=admin_password \
    -e COUCHDB_DBNAME=sophia-fiches \
    adentes/sophia-couchdb
``` 

Le serveur est disponible aussi à l'adresse http://VOTRE_IP:5984 (http://VOTRE_IP:5984/_utils/session.html pour l'authentification)
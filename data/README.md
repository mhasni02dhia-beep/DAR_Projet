# Dossier de donnÃ©es

Ce dossier contient la base SQLite **crÃ©Ã©e automatiquement** au premier
dÃ©marrage du serveur :

```
data/masalle.db
```

## Fonctionnement

- Le serveur crÃ©e le fichier s'il n'existe pas.
- Le schÃ©ma `rooms` et `bookings` est crÃ©Ã© automatiquement.
- Trois salles de dÃ©monstration sont insÃ©rÃ©es au premier dÃ©marrage.
- La base est partagÃ©e par REST et SOAP.
- Les fichiers `masalle.db-wal` et `masalle.db-shm` peuvent apparaÃ®tre :
  ils sont normaux en mode WAL.

## RÃ©initialiser

ArrÃªter le serveur, puis :

```bat
scripts\06-reset-db.bat
```

ou supprimer manuellement `data/masalle.db`.

## Remarque pour la livraison

Le fichier `masalle.db` n'est pas indispensable dans l'archive : il est recrÃ©Ã©
automatiquement. Le laisser permet toutefois de retrouver immÃ©diatement les
donnÃ©es d'une dÃ©monstration prÃ©cÃ©dente.

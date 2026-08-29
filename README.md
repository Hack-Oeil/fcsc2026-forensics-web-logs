# FCSC 2026 Web Logs

Vous avez à disposition les logs d’un serveur web exposé sur Internet. Du fait de son exposition publique, des tentatives d’attaques variées existent dans les logs.

Trouvez le CWE ID de l’attaque qui a réussi au sein des logs de ce serveur web (ex: CWE-79). Donnez la date où l’attaque a réussi (format : MM/DD) Donnez les routes requêtées pour lesquelles l’attaque a fonctionné. Les requêtes doivent être dans l’ordre temporel, séparées par des tirets ‘-’ ‘(ex: /var/log/access.log-/index?params=value).

**Note** : dans cette attaque, l’attaquant a réussi à extraire des fichiers sensibles.

Format du flag : `FCSC{CWE-XXXXX-MM/DD-requests}`

Auteur : mln

Origine : [Web Logs](https://hackropole.fr/fr/challenges/forensics/fcsc2026-forensics-web-logs/)


## Challenge
[files/webserver.log](files/webserver.log)

-----------

## Installation manuel
Vous n'utilisez pas l'application **les CTFs de Cyrhades** ? C'est dommage !
Mais voici comment installer ce CTF manuellement :

> git clone https://github.com/Hack-Oeil/fcsc2026-forensics-web-logs.git

> cd fcsc2026-forensics-web-logs


-----------

## Sur le site officiel hackropole.fr
> https://hackropole.fr/fr/challenges/forensics/fcsc2026-forensics-web-logs/

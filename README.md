# visite
Appli de visite hors réseau - Diag Pro Eco : descriptif amiante / plomb
Adresse : https://diagproeco.github.io/visite/

Une visite = une seule dictée pour tout le logement, le plan lettré en photo, et des pièces séparées pour qui préfère.
Tout s'enregistre dans le téléphone au fur et à mesure, même sans réseau ; « Envoyer à Claude » partage la dictée, le plan et les photos.

Version 8.0 du 16/12/2026 : sécurités pour ne plus rien perdre. L'usage de l'appli ne change pas.
Copie de secours : le texte de chaque visite est aussi gardé à part dans le téléphone (hors de la base des visites) ; chaque enregistrement porte
un numéro qui monte, et au démarrage ce qui manque dans la base est repris de la copie. Si le téléphone ferme la base, elle est rouverte toute seule.
Sauvegarde zip dans Téléchargements (Dictée.txt, visite.json, plan et photos) : toute seule toutes les 10 minutes s'il y a du nouveau
(sans réseau, sans Drive ou Drive en erreur), à « Terminé », et avec le bouton « Sauvegarder dans le téléphone ». Les zips automatiques sont légers :
tout le texte à chaque fois, et seulement les photos pas encore sauvegardées. « Reprendre une sauvegarde » (accueil) remet une visite dans l'appli
à partir d'un ou de plusieurs zips, sans jamais rien écraser (une visite différente revient à côté, en copie).
Envoi au Drive tout seul dès qu'il y a du réseau, par le même script Google privé et la même activation que l'appli Pathologies audit
(les deux applis sont à la même adresse : l'activation faite dans l'une sert à l'autre ; on peut aussi coller la clé dans Visite).
Dans le Drive de Diagproeco, dossier « Pathologies audit », un dossier par visite « AAAA-MM-JJ Amiante-plomb <dossier> » : Relevé.txt
(le texte de « Envoyer à Claude »), le plan et les photos, avec les noms cités dans le texte. La clé n'est jamais stockée ici ;
l'adresse du script n'y figure que chiffrée avec la clé (AES-GCM), comme dans l'appli Pathologies.
L'envoi et les sauvegardes ne modifient jamais une visite : ils la lisent, et notent à part où ils en sont.
Alertes rouges à l'accueil : envoi au Drive pas activé, clé refusée, mémoire de l'appli pas protégée, presque plus de place.
Le bandeau « nouvelle version » ne revient plus juste après une mise à jour.

Version 7.0 du 13/12/2026 : plus de partie audit (l'audit énergétique se fait dans l'appli Pathologies audit).
Les anciennes visites d'audit restées dans un téléphone ne sont pas effacées : elles s'ouvrent en « Ancien audit »,
se relisent, s'envoient à Claude avec le même texte qu'avant et se suppriment.
Chaque photo est rattachée à sa visite dès qu'elle est rangée (avant : à la fin de la série).
sw.js ne supprime plus que les anciennes copies de cette appli (avant, il effaçait la copie hors réseau des autres applis du site).

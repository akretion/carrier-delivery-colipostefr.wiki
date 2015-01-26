
# TODO


Merci d'affecter des personnes à ces tâches et/ou d'indiquer des priorités

## Laposte_api

https://github.com/akretion/laposte_api

- [ ] duplicate code: on a ce code https://github.com/akretion/laposte_api/blob/master/laposte_api/label_helper.py dans 3 de nos libs/module transporteurs. C'est juste un script pour valider les datas en entrée. Il faudrait que cela soit plus générique et réutilisable sans duplicate: des suggestions ? 
- [ ] revoir les tests unitaires qui sont pourris (du coup ça utilise des tests unitaires, mais ça n'en est pas): https://github.com/akretion/laposte_api/blob/master/laposte_api/test_coliposte.py. Avoir des tests unitaires pour ce genre de focntion: https://github.com/akretion/laposte_api/blob/master/laposte_api/colissimo_and_so.py#L364. Avoir des tests unitaires pour So Colissimo. 
- [ ] le fichier laposte_api/colissimo_and_so.py pourrait être découpé en 3 ou 4 fichiers selon les classes
- [ ] au niveau du webservice international, il serait intéressant de capturer la requete (en cas d'échec) sous la forme xml, et la remonter dans Odoo (en pièces jointes?) car sans xml ColiPoste ne sait pas débugguer. Je n'ai pas réussi avec suds: tester avec suds-jurko. Le web service est friand de java pointer null exeception comme réponse de fail: très utile
- [ ] améliorer le readme (notamment so_colissimo)
- [ ] très optionnel: faire évoluer et cleaner cette library pour qu'elle puisse être facilement être appeler depuis un autre langage: php, ruby, java par exemple; j'envoi du json depuis mon langage et j'ai ma réponse en json. Pourquoi faire cela: ColiPoste va faire évoluer ses services notamment pour l'outre-mer, donc autant ne pas diluer les efforts de tous pour être à jour
- [ ] avoir un maximum de logs des appels webservice vers laposte dans odoo, pour diagnostiquer les pbs
- [ ] pour les pays qui n'ont pas de code postaux (cameroun), demander à laposte comment on est censé faire, alors que le champ "zip" est obligatoire dans l'appel au webservice (ça marche si on met "." dans le champ zip pour contourner le pb)
- [ ] sur les étiquettes internationales, le nom du partenaire est écrit 2 fois
- [ ] sur les étiquettes internationales, street est en dessous de street2

## ColiPoste

- [ ] faire évoluer file_exchange (utilisé pour l'EDI fin de journée) vers la nouvelle solution pour échanger des fichiers qui prend en compte tous les besoins: mix connector_file + solution markus + file_exchange (v8 only) : c2c et Akretion doivent s'y coller.
- [ ] en cas d'échec du webservice internationale: envoyer en un clic le fichier xml d'appel à solutions.colissimo@laposte.fr: comme ça en cas d'erreur le client est autonome et se débrouille avec Coliposte
- [ ] EDI fin de journée: j'ai appris le 13/1/2015 lors d'un échange téléphonique avec la hotline EDI de la Poste que la méthode "control.file" était obsolète, et que tout le monde devrait passer d'ici qq mois à la méthode "rename/.ok". J'ai déjà du code qui marche en ".ok", mais il faudrait une implémentation générique dans file-exchange.
- [ ] sortir du module coliposte le code qui écrit le poids sur stock.quant.package et mettre ça dans un module générique OCA existant


## Colissimo

- [ ] Alexis a refactoré new-report-instrastat, donc la dépendance (l10n_fr_intrastat_product) est impacté. Sans doute utile de passer au nouveau découpage de module: interroger Alexis
- [ ] Alexis a fait un CN23 en aeroo mais si qlqu'un a un peu de temps il pourrait le faire en qweb.
- [ ] Alexis a beaucoup travaillé sur l'ergonomie en v8 pour les transporteurs (jeter un coup d'oeil à ses modules genre https://github.com/OCA/stock-logistics-tracking/pull/3) et lui demander son avis
- [ ] Pousser ce point dans base_delivery_carrier_label https://github.com/akretion/carrier-delivery-colipostefr/blob/8.0/delivery_carrier_colipostefr/stock.py#L368
- [ ] Alexis a commencé de mettre du code en v8 pour afficher le lien vers l'url de tracking: il faudra rendre cela générique
- [ ] traduction du rapport du module 'delivery_carrier_deposit', j'ai pas tout saisi des subtilités de traduction qweb et je n'ai plus beaucoup le temps.


## So Colissimo

- [ ] So Colissimo utilise file exchange non seulement pour l'EDI fin de journée mais aussi pour récupérer le fichier 'point relais' de 14 000 adresses. On mets à jour les données d'Odoo avec ce fichier tous les jours grâce à file exchange. Le code fonctionne mais est assez grade. Nécessité de rester avec des requetes sql sinon les performances sont catastrophiques.
- [ ] Porter So Colissimo en v8 (avant cela revoir le module v7)

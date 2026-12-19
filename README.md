# SharePy : audit de sécurité d'une plateforme web

J'ai audité une plateforme web **volontairement mal configurée**, comme le ferait un prestataire : trouver les failles, les corriger, puis vérifier que la correction tient.

## Résultat

**15 failles critiques** de configuration identifiées, corrigées, puis retestées.

## Démarche

🔎 **Reconnaissance et scan** : Nmap, Nikto et Nuclei pour repérer les services exposés et les mauvaises configurations.

🛠️ **Correction** : durcissement de la plateforme (Nginx, PostgreSQL, Docker Compose).

✅ **Retest** : nouveaux scans pour confirmer que chaque faille est bien fermée.

## Outils

`Nmap` `Nikto` `Nuclei` `FastAPI` `PostgreSQL` `Nginx` `Docker Compose`

## Ce que j'ai appris

Trouver une faille est la moitié du travail. L'autre moitié, c'est de l'expliquer clairement et de prouver qu'elle est corrigée.

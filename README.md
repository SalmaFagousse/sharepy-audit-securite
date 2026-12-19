![header](https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,100:ff4fa3&height=140&section=header&text=SharePy&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=40)

![Nmap](https://img.shields.io/badge/Nmap-ff4fa3?style=flat-square) ![Nikto](https://img.shields.io/badge/Nikto-8b5cf6?style=flat-square) ![Nuclei](https://img.shields.io/badge/Nuclei-ff4fa3?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-8b5cf6?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-ff4fa3?style=flat-square) ![Nginx](https://img.shields.io/badge/Nginx-8b5cf6?style=flat-square) ![Docker Compose](https://img.shields.io/badge/Docker%20Compose-ff4fa3?style=flat-square)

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

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,100:ff4fa3&height=80&section=footer)

# Mon Portfolio - Version 1.0

Portfolio personnel développé from scratch présentant mes formations, projets et compétences.

## 🚀 Technologies utilisées

- **Frontend :** HTML5, CSS3, JavaScript, Bootstrap
- **Backend :** PHP
- **Base de données :** MySQL
- **Bibliothèques :** jQuery (carousel)

## ✨ Fonctionnalités

- Présentation des formations
- Portfolio de projets
- Carousel jQuery interactif
- Formulaire de contact fonctionnel
- Design responsive avec Bootstrap

## 📦 Installation

### Prérequis
- PHP 7.0 ou supérieur
- MySQL/MariaDB
- Serveur web (Apache/Nginx)

### Étapes d'installation

1. Clonez le repository
```bash
git clone https://github.com/GabrielG-prog/portfolioV1-from-scratch.git
cd mon-portfolio
```

2. Importez la base de données
```bash
# Dans phpMyAdmin ou en ligne de commande
mysql -u username -p nom_base < database/portfolio.sql
```

3. Configurez la connexion à la base de données
```bash
cp config/db.example.php config/db.php
# Éditez config/db.php avec vos identifiants
```

4. Lancez le serveur
```bash
# Avec PHP
php -S localhost:8000

# Ou placez les fichiers dans votre dossier www/htdocs
```

## 🌐 Déploiement

Ce portfolio a été initialement déployé sur IONOS avec FileZilla.
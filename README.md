<h1 align="center">📦 GestionProduit</h1>

<p align="center"><em>Application PHP MVC de gestion de catalogue : produits, catégories, stock et utilisateurs.</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/statut-fonctionnel-28C840?style=for-the-badge" alt="statut : fonctionnel">
  <img src="https://img.shields.io/badge/PHP-8-1E2A4A?style=for-the-badge&logo=php&logoColor=FFFFFF" alt="PHP : 8">
  <img src="https://img.shields.io/badge/MySQL-PDO-1E2A4A?style=for-the-badge&logo=mysql&logoColor=FFFFFF" alt="MySQL : PDO">
  <img src="https://img.shields.io/badge/architecture-MVC%20sans%20framework-1E2A4A?style=for-the-badge" alt="architecture : MVC sans framework">
  <img src="https://img.shields.io/badge/licence-MIT-1E2A4A?style=for-the-badge" alt="licence : MIT">
</p>

## 🎯 Objectifs du projet

- Mettre en pratique l'**architecture MVC** en PHP, sans framework
- Gérer un catalogue complet avec un **CRUD** sur les produits et les catégories
- Appliquer les **bonnes pratiques de sécurité web** : CSRF, sessions, hachage des mots de passe, requêtes préparées

## ✨ Fonctionnalités principales

- Inscription et connexion, avec des rôles **utilisateur** et **administrateur**
- CRUD des **produits** et des **catégories**
- Recherche et filtre par catégorie
- **Alertes de stock** bas et rupture
- Tableau de bord administrateur et gestion des utilisateurs
- Interface responsive sans dépendance externe

## 🛠️ Technologies

PHP 8 · MySQL (local) / PostgreSQL (en ligne) · PDO · HTML5 · CSS3 · Vercel

## 📸 Aperçu

<p align="center">
  <img src="docs/captures/tableau-de-bord.png" alt="Tableau de bord administrateur" width="100%">
</p>
<p align="center">
  <img src="docs/captures/produits.png" alt="Liste des produits avec filtre et niveaux de stock" width="74%">
  <img src="docs/captures/produits-mobile.png" alt="Liste des produits sur mobile" width="22%">
</p>
<p align="center"><sub>Captures prises en local avec des données d'exemple.</sub></p>

## Structure

```
index.php              routeur (index.php?page=…&action=…)
config.php             BDD (MySQL en local, Postgres en ligne), session, helpers, CSRF
controleurs/           Accueil, Auth, Produit, Categorie, Admin
vues/                  gabarit (entete/pied) + pages ; vues/public/style.css
api/index.php          point d'entrée Vercel
database/              schémas MySQL et Postgres
vercel.json            runtime PHP (vercel-php) + routage
```


## ⚙️ Installation en local (XAMPP)

```bash
git clone https://github.com/ndiayedjibyew2/GestionProduit.git
```

1. Copiez le dossier dans `C:\xampp\htdocs\gestions_produits_mvc`.
2. Démarrez **Apache** et **MySQL** depuis le panneau XAMPP.
3. Dans phpMyAdmin, créez la base `gestion_produits` puis importez `database/schema.mysql.sql`.
4. Ouvrez http://localhost/gestions_produits_mvc/.

## 🧭 Utilisation

1. Créez un compte depuis **Inscription**.
2. Passez ce compte en administrateur dans phpMyAdmin : `UPDATE utilisateur SET role = 'admin' WHERE email = 'votre@email.com';`
3. Ajoutez des catégories, puis des produits avec leur stock.
4. Suivez les alertes de stock depuis le tableau de bord.

## En ligne (Vercel + Supabase)

La base Postgres est le projet Supabase **gestion-produits** (tables déjà créées, catégories et produits importés).

1. Récupérer l'URL de connexion : Supabase → projet *gestion-produits* → **Connect** → **Transaction pooler**.
   Si besoin, définir le mot de passe de la base : *Project Settings → Database → Reset database password*.
2. Dans ce dossier :

```powershell
npx vercel login
npx vercel link --yes --project gestion-produits
npx vercel env add DATABASE_URL production
npx vercel deploy --prod
```

3. Créer son compte sur le site, puis le passer administrateur dans Supabase → SQL Editor :

```sql
UPDATE utilisateur SET role = 'admin' WHERE email = 'votre@email.com';
```

## Améliorations apportées

- Sécurité : jetons CSRF sur tous les formulaires, suppressions en POST, échappement systématique à l'affichage
  (corrige le double encodage `d&#039;…`), régénération de l'ID de session à la connexion, cookies `HttpOnly`/`SameSite`,
  mots de passe de 8 caractères minimum.
- Code : routeur avec liste blanche, contrôleurs nettoyés, formulaires créer/modifier fusionnés, validation stricte,
  HTML du tableau de bord réparé, nom de fichier `AuthControleur.php` corrigé (sensible à la casse sous Linux).
- Fonctionnalités : recherche et filtre par catégorie, alertes de stock bas/rupture, tableau de bord enrichi,
  promotion/rétrogradation des utilisateurs, page 404.
- Interface : nouveau design responsive (menu mobile), sans dépendance externe (plus de jQuery/DataTables).
- Déploiement : compatible Vercel (sessions stockées en base car les fonctions serverless n'ont pas de disque partagé).

## 📄 Licence

Projet sous licence [MIT](LICENSE).

## 👤 Auteur

**Djiby Ndiaye**, étudiant en Licence 3 IAGE (Informatique Appliquée à la Gestion des Entreprises), ISI Keur Massar, Dakar

[LinkedIn](https://www.linkedin.com/in/djiby-ndiaye-6b829a224/) · [GitHub](https://github.com/ndiayedjibyew2) · Ndiayedjibyew2@gmail.com

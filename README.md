[English](README.en.md)

# Boutique d'escalade en ligne (Laravel) (travail d'équipe)

Boutique de matériel d'escalade : catalogue de produits, vue produit, inscription et connexion (Laravel Breeze), migrations, seeders et tests.

## Contexte

- **Cours** : Applications web transactionnelles
- **Session** : Automne 2026
- **Établissement** : Collège Ahuntsic (AEC Programmation web)

## Travail d'équipe

Travail d'équipe avec un autre étudiant. 19 commits du coéquipier et 5 de William dans l'historique Git du dossier de départ. Le code d'Auth vient de Laravel Breeze.


## Fonctionnalités

- Catalogue de produits (affichage, détails)
- Inscription et connexion (Laravel Breeze)
- Migrations et seeders (Base de données SQLite)
- Vue produit avec design Tailwind CSS
- Système de panier

## Technologies

- Laravel (PHP)
- Blade
- Tailwind CSS
- Vite
- SQLite

## Lancer le projet

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run dev
php artisan serve
```

Le code est à la racine du dépôt.

## Structure

- `app/Models/` — Modèles (Produit, Commande, Utilisateur, Panier, Coupon, Remboursement, Statut)
- `app/Providers/` — Providers (AppServiceProvider)
- `app/View/Components/` — Composants (AppLayout, GuestLayout)
- `app/Http/Controllers/` — Contrôleurs (AuthController, CommandeController, PanierController, ProduitController, ProfileController, RemboursementController)
- `app/Http/Requests/` — Form requests (LoginRequest, ProfileUpdateRequest)
- `database/factories/` — Factory (UserFactory)
- `database/seeders/` — Seeders (DatabaseSeeder, ProduitSeeder, PanierSeeder, CommandeSeeder, CouponSeeder, RemboursementSeeder, StatutSeeder)

## Licence

MIT (voir LICENSE)

## Auteur

William Duplessis
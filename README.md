# E-commerce — Backend

API Node.js/Express d'une boutique e-commerce (produits, utilisateurs, commandes).

## Stack technique

- Express
- MongoDB (Mongoose)

## Structure du projet

```text
E-commerce — Backend/
├── README.md
├── models/
│   ├── Cart.js
│   ├── Order.js
│   ├── Product.js
│   └── User.js
├── package-lock.json
├── package.json
├── routes/
│   ├── Auth.js
│   ├── cartRoute.js
│   ├── orderRoute.js
│   ├── productRoute.js
│   ├── stripe.js
│   ├── userRoute.js
│   └── verifyToken.js
└── src/
    └── index.js
```

## Installation et lancement

```bash
npm install
npm run start
```

## Variables d'environnement

Créer un fichier `.env` (non versionné) contenant :

```env
CRYPTO_PASS=
DB_CONNECT=
JWT_SEC=
PORT=
STRIPE_KEY=
```

## Auteur

Ouattara Kiboyou Mohamed — [@kiboyou](https://github.com/kiboyou)

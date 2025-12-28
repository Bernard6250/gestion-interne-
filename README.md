# 🏢 Application de Gestion Multi-Services

Application web interne pour la gestion d'entreprises multi-activités en Afrique.

## 📋 Fonctionnalités

### 1. 💪 Salle de Gym
- Enregistrement des entrées journalières (1000 FCFA)
- Gestion des abonnements (hebdomadaire, mensuel, trimestriel)
- Suivi des abonnés et validation des abonnements
- Historique complet des paiements

### 2. 🚗 Lavage Auto/Moto
- Enregistrement rapide des lavages
- Moto: 500 FCFA
- Voiture: 1000 FCFA
- Statistiques en temps réel

### 3. 🍽️ Restauration
- Gestion du menu
- Prise de commandes
- Calcul automatique des totaux
- Historique des ventes

### 4. 📈 Rapports Financiers
- Vue d'ensemble par activité
- Filtrage par période
- Détails journaliers
- Export possible

## 🚀 Installation

1. Téléchargez tous les fichiers
2. Ouvrez `index.html` dans votre navigateur

## 🔐 Connexion

**Identifiants par défaut:**
- Admin: `admin` / `admin`
- Employé: `employe` / `employe`

## 💾 Stockage des Données

Les données sont stockées localement dans le navigateur via **LocalStorage**.

⚠️ **Important:** Ne pas effacer les données du navigateur pour conserver l'historique.

## 🛠️ Technologies Utilisées

- HTML5
- CSS3 (Flexbox / Grid)
- JavaScript Vanilla (ES6+)
- LocalStorage API

## 📱 Responsive Design

L'application est compatible avec:
- 💻 Desktop
- 📱 Tablette
- 📱 Mobile

## 🎨 Structure du Projet

```
gestion-app/
│
├── index.html              # Page de connexion
├── dashboard.html          # Tableau de bord
├── gym.html               # Module Gym
├── lavage.html            # Module Lavage
├── restaurant.html        # Module Restaurant
├── rapports.html          # Rapports financiers
│
├── assets/
│   ├── css/
│   │   └── style.css      # Styles globaux
│   │
│   └── js/
│       ├── auth.js        # Authentification
│       ├── common.js      # Fonctions communes
│       ├── dashboard.js   # Logique tableau de bord
│       ├── gym.js         # Logique gym
│       ├── lavage.js      # Logique lavage
│       ├── restaurant.js  # Logique restaurant
│       └── rapports.js    # Logique rapports
│
└── README.md              # Documentation
```

## ✨ Fonctionnalités Avancées

- 🔍 Recherche d'abonnés
- 📅 Filtrage par date
- 💰 Calculs automatiques
- 📊 Statistiques en temps réel
- 🎯 Interface intuitive
- ⚡ Réactivité instantanée

## 🔄 Évolutions Futures Possibles

- [ ] Connexion à une vraie base de données
- [ ] Gestion multi-utilisateurs avancée
- [ ] Export PDF des rapports
- [ ] Notifications push
- [ ] Mode hors ligne amélioré
- [ ] Graphiques et visualisations
- [ ] Gestion des stocks
- [ ] Facturation automatique

## 📞 Support

Pour toute question ou amélioration, contactez l'administrateur système.

---

**Version:** 1.0.0  
**Date:** 2025  
**Développé pour:** Entreprises de services en Afrique

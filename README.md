# template-dashboard-react
Stripe webhook handler with Node.js,  Express, PostgreSQL and email notifications
# Template Dashboard React — Charts + JWT + Dark Mode



![React](https://img.shields.io/badge/React-18-blue)




![Vite](https://img.shields.io/badge/Vite-5-purple)




![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-blue)




![License](https://img.shields.io/badge/License-MIT-yellow)



Modern React dashboard with charts, JWT auth,
dark mode and REST API integration.

## 🛠 Stack
- React 18 + Vite
- TailwindCSS
- Recharts (graphiques)
- Axios + React Query
- React Router v6
- Zustand (state management)
- Docker + Nginx

## ✅ Fonctionnalités
- [ ] Authentification JWT (login/logout)
- [ ] Layout sidebar + topbar responsive
- [ ] Cards de statistiques (KPIs)
- [ ] Graphique ligne (évolution)
- [ ] Graphique barres (comparaisons)
- [ ] Graphique camembert (répartition)
- [ ] Tableau paginé avec filtres
- [ ] Dark mode / Light mode
- [ ] Skeleton loading (UX)
- [ ] Export CSV
- [ ] Responsive mobile + desktop

## 📁 Structure
\```
template-dashboard-react/
├── src/
│   ├── components/
│   │   ├── charts/
│   │   │   ├── LineChart.jsx
│   │   │   ├── BarChart.jsx
│   │   │   └── PieChart.jsx
│   │   ├── layout/
│   │   │   ├── Sidebar.jsx
│   │   │   └── Topbar.jsx
│   │   └── ui/
│   │       ├── Card.jsx
│   │       ├── Table.jsx
│   │       └── Button.jsx
│   ├── pages/
│   │   ├── Dashboard.jsx
│   │   ├── Login.jsx
│   │   └── NotFound.jsx
│   ├── hooks/
│   ├── services/
│   │   └── api.js
│   └── store/
│       └── authStore.js
├── public/
├── docker-compose.yml
├── Dockerfile
├── .env.example
└── README.md
\```

## ⚙️ Installation
\```bash
git clone [repo-url]
cd template-dashboard-react
cp .env.example .env
# Ajouter VITE_API_URL dans .env
npm install
npm run dev
\```

## 📌 Règles
- Commits en anglais
- Une branche par fonctionnalité
- PR obligatoire avant merge sur main
- Screenshots obligatoires dans le README

## 👤 Assigné à
Membre Frontend (solide)

## 📅 Deadline
Vendredi

## 📞 Support
Telegram : #tech-support

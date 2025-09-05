marvel-card-bot/
│
├── backend/               # Node.js/Express backend for API & JWT
│   ├── models/            # Database models (User, Card, Trade, etc.)
│   ├── routes/            # API routes (auth, cards, trades, etc.)
│   ├── controllers/       # Logic for each route
│   ├── utils/             # Helper functions (JWT, random card gen, etc.)
│   └── app.js
│
├── whatsapp-bot/          # WhatsApp bot (Node.js with Baileys or Venom)
│   ├── bot.js             # Main bot logic
│   ├── commands/          # Command handlers (battle, trade, claim, etc.)
│   └── utils/
│
├── frontend/              # Website (React + JWT login)
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
│
├── ai-search/             # AI powered search (OpenAI API or similar)
│   └── ai.js
│
├── images/                # Card images (URLs or local assets)
│
├── database/              # MongoDB or PostgreSQL scripts
│
└── README.md# WhatsApp-bot

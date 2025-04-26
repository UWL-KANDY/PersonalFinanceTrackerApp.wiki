# FinanceFlow - Complete Documentation

## 📂 Project Structure
```tree
financeflow/
├── public/               # Static assets
│   ├── placeholder.svg
│   └── robots.txt
├── src/
│   ├── components/       # Reusable UI (Button, Card, etc.)
│   ├── contexts/         # Auth & Theme contexts
│   ├── hooks/            # useTransactions, useBudget
│   ├── integrations/     # Supabase clients
│   ├── lib/              # Financial calculators
│   ├── pages/            # App routes (Dashboard, Settings)
│   └── supabase/         # Client configuration
├── .gitignore
├── config.toml           # Project config
├── tailwind.config.ts    # Tailwind customization
└── vite.config.ts        # Build config
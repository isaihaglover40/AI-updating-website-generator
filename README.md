# AI-Updating Website Generator

An AI-powered website generator that transforms old, bare, or outdated business websites into modern, user-friendly sites. Perfect for small and medium-sized businesses (50+ demographic focus).

## 🎯 Vision

Generate beautiful, fully functional websites for businesses by:
- Scraping business data from Yelp/Apple Maps
- Using Claude AI to generate content, design suggestions, and SEO optimization
- Creating clean, modern HTML/CSS/JS websites
- Offering subscription plans for regular updates and maintenance

## 🛠 Tech Stack

- **Backend**: Node.js/Express
- **Frontend**: React
- **Database**: Supabase (PostgreSQL)
- **AI**: Claude (Anthropic)
- **Output**: HTML/CSS/JavaScript (self-hosted)

## 📋 Project Structure

```
AI-updating-website-generator/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── models/
│   │   └── utils/
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── styles/
│   └── package.json
├── templates/
│   └── website-templates/
├── docs/
│   └── api.md
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16+)
- React knowledge
- Supabase account
- Claude API key (Anthropic)

### Installation

1. Clone this repository
2. Install backend dependencies:
   ```bash
   cd backend
   npm install
   ```
3. Install frontend dependencies:
   ```bash
   cd ../frontend
   npm install
   ```
4. Set up environment variables (see `.env.example`)
5. Configure Supabase database
6. Start development servers

## 💡 Features

- **AI Content Generation**: Uses Claude to generate compelling business descriptions, services, and SEO content
- **Website Builder UI**: Interactive React interface to customize generated websites
- **HTML Export**: Clean, modern HTML/CSS/JS output ready for deployment
- **Template System**: Multiple responsive templates for different industries
- **Update Management**: Track subscriptions and manage website updates
- **Portfolio**: Store and showcase all generated websites

## 📊 Business Model

- **One-time payment**: Initial website generation
- **Subscription plans**: Regular updates every 3-6 months
- **Per-update charges**: For non-subscription clients

## 🎨 Target Market

Small and medium-sized businesses in:
- Strip malls
- Regular malls
- Local shops
- Service providers
- Focus on 50+ demographic

## 📚 Documentation

See `docs/api.md` for API documentation and integration details.

## 🤝 Contributing

This is a solo project. Suggestions welcome!

## 📝 License

MIT

---

**Status**: Early prototype development
**Last Updated**: 2026-07-01

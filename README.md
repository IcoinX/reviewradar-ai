# ReviewRadar AI

AI-powered review monitoring platform for Google, Trustpilot, TripAdvisor, and La Fourchette. Get real-time alerts, sentiment analysis, and automated response suggestions.

![ReviewRadar AI](https://reviewradar-ai.vercel.app)

## Features

- **Multi-Platform Monitoring**: Track reviews from Google, Trustpilot, TripAdvisor, and La Fourchette in one dashboard
- **AI Sentiment Analysis**: Grok 4.1-powered sentiment analysis helps you understand customer emotions at scale
- **Smart Alerts**: Get instant notifications for negative reviews and emerging trends
- **Response Templates**: Save time with AI-generated response templates tailored to each review
- **Competitor Tracking**: Monitor your competitors' reviews and compare your performance
- **Cost-Optimized AI**: Smart batching and caching keep your AI analysis costs low

## Tech Stack

- Next.js 16 with App Router
- TypeScript
- Tailwind CSS v4
- Radix UI Components
- Recharts for analytics
- Grok 4.1 for AI analysis

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/reviewradar-ai.git
cd reviewradar-ai
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
```

Edit `.env.local` with your API keys:
```
# Grok/xAI API (optional - uses mock data if not provided)
XAI_API_KEY=your_xai_api_key

# Optional: Database URL for production
DATABASE_URL=your_database_url
```

4. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser.

### Building for Production

```bash
npm run build
```

The static files will be in the `dist` folder.

## Deployment

### Vercel (Recommended)

#### Option 1: Vercel CLI

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Login to Vercel:
```bash
vercel login
```

3. Deploy:
```bash
vercel --prod
```

#### Option 2: Vercel Dashboard

1. Push your code to GitHub
2. Import the repository in Vercel Dashboard
3. Configure build settings:
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Deploy!

### Other Platforms

The build output in `dist/` is a static site and can be deployed to any static hosting:
- Netlify
- Cloudflare Pages
- AWS S3 + CloudFront
- GitHub Pages

## Project Structure

```
reviewradar-ai/
├── app/
│   ├── api/              # API routes
│   ├── dashboard/        # Dashboard page
│   ├── landing/          # Landing page
│   ├── globals.css       # Global styles
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Home page
├── components/
│   ├── ui/               # UI components
│   ├── dashboard-overview.tsx
│   ├── reviews-list.tsx
│   ├── alerts-panel.tsx
│   ├── response-templates.tsx
│   ├── competitor-tracking.tsx
│   └── pricing-section.tsx
├── lib/
│   ├── utils.ts          # Utility functions
│   ├── data.ts           # Mock data
│   └── ai-service.ts     # AI integration
├── types/
│   └── index.ts          # TypeScript types
├── dist/                 # Build output
├── next.config.ts
├── package.json
└── README.md
```

## Pricing

### Free Plan ($0/month)
- Up to 50 reviews/month
- Google & Trustpilot monitoring
- Basic sentiment analysis
- Email notifications
- 5 response templates

### Pro Plan ($29/month)
- Unlimited reviews
- All 4 platforms monitored
- Grok 4.1 AI analysis
- Real-time alerts
- Unlimited response templates
- Competitor tracking (5 competitors)
- Priority support

### Enterprise ($99/month)
- Everything in Pro
- Unlimited competitors
- Custom AI model training
- API access
- Dedicated account manager
- SLA guarantee

## AI Integration

The app includes a mock AI service for demonstration. To use real Grok 4.1:

1. Get an API key from [xAI](https://x.ai)
2. Add it to your `.env.local` file
3. Update `lib/ai-service.ts` to make actual API calls

The current implementation includes:
- Sentiment analysis
- Response generation
- Keyword extraction
- Emotion detection
- Cost optimization utilities

## Customization

### Adding New Platforms

1. Update `types/index.ts`:
```typescript
platform: 'google' | 'trustpilot' | 'tripadvisor' | 'lafourchette' | 'newplatform'
```

2. Add platform config in `lib/data.ts`

3. Update UI components to show the new platform

### Custom AI Prompts

Modify the prompts in `lib/ai-service.ts` to customize:
- Sentiment analysis criteria
- Response tone and style
- Keyword extraction rules

## API Routes

### POST /api/analyze
Analyze text sentiment.

Request:
```json
{
  "text": "The review text to analyze"
}
```

Response:
```json
{
  "analysis": {
    "sentiment": "positive",
    "score": 0.95,
    "keywords": ["service", "staff"],
    "summary": "Great experience",
    "emotions": {
      "joy": 0.8,
      "anger": 0.1,
      "sadness": 0.1,
      "fear": 0.1,
      "surprise": 0.2
    }
  }
}
```

## License

MIT License - feel free to use for personal or commercial projects.

## Support

For support, email support@reviewradar.ai or open an issue on GitHub.

---

Built with ❤️ using Next.js and Grok AI

# LION//CITY

An independent creative universe for artists, stories, digital culture and commerce. The visual direction combines a neon cyberpunk atmosphere with expressive contemporary art and a premium gold accent. This project is not affiliated with Cannes Lions or Cyberpunk: Edgerunners.

## Current MVP

- Responsive landing page and creative manifesto
- Discover gallery with category filters and search
- Artwork detail experience: story, inspiration, process and indicative price
- Artist directory
- Marketplace-style listing view
- Artist interest form (front-end prototype)
- Local likes/saves during the current session

## Stack

- React + TypeScript + Vite
- Framer Motion
- Lucide icons
- Custom responsive CSS

## Run locally

Requires Node.js 20+.

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Important prototype notes

Authentication, persistent artist profiles, uploads, checkout, payments, order fulfilment, licensing, moderation and database storage are not connected yet. The artwork is sample content and remote Unsplash imagery. Prices are illustrative. Do not treat the enquiry action as a real purchase.

## Suggested next phase

1. Supabase project, schema, Auth and Row Level Security
2. Artist onboarding and persistent profiles
3. Artwork upload with process images and story fields
4. Marketplace orders, licensing and seller payout model
5. M-PESA Daraja integration and international payment provider
6. Admin moderation, copyright reporting and artist verification

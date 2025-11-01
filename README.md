# Smart Tourist Safety App

A comprehensive web application designed to enhance tourist safety through AI-powered geo-fencing, blockchain-based digital IDs, and real-time SOS capabilities.

## Features

- ✅ AI Geo-Fencing Safety Alerts
- ✅ Blockchain-based Digital ID
- ✅ SOS Emergency Feature
- ✅ Tourist Dashboard
- ✅ Police/Safety Authority Panel
- ✅ Real-time Location Tracking
- ✅ Danger Zone Alerts
- ✅ Photo Gallery

## Tech Stack

- **Frontend**: Next.js 14, React, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Firebase
- **Map**: Google Maps API / OpenStreetMap
- **Blockchain**: Web3.js (dummy implementation)
- **Auth**: Firebase Authentication / JWT

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Set up environment variables:
Create a `.env.local` file:
```
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
├── app/                 # Next.js app directory
│   ├── (auth)/         # Authentication pages
│   ├── dashboard/      # Dashboard pages
│   └── api/            # API routes
├── components/          # Reusable components
├── lib/                # Utilities and configurations
├── types/              # TypeScript types
└── public/             # Static assets
```

## Pages

- Landing Page
- Tourist Login/Signup
- Police Login
- Tourist Dashboard
- Police Dashboard
- Gallery
- Map & Safety Zones
- SOS Screen


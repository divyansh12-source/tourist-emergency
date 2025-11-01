# Installation & Setup Guide

## Prerequisites

- Node.js 18.x or higher
- npm or yarn package manager
- (Optional) Google Maps API key for map features
- (Optional) Firebase account for backend services

## Step-by-Step Installation

### 1. Clone/Download the Project

If you have the project files, navigate to the project directory:
```bash
cd "smart tourist safety"
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required packages including:
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Firebase
- Google Maps API
- And other dependencies

### 3. Environment Variables Setup

Create a `.env.local` file in the root directory:

```env
# Firebase Configuration (Optional - for production)
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id

# Google Maps API Key (Optional - will use OpenStreetMap if not provided)
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# JWT Secret (Change this in production!)
JWT_SECRET=smart-tourist-safety-secret-key-change-in-production
```

**Note**: For demo purposes, the app works without these keys. Firebase and Google Maps are optional.

### 4. Run Development Server

```bash
npm run dev
```

The app will be available at [http://localhost:3000](http://localhost:3000)

### 5. Build for Production

```bash
npm run build
npm start
```

## Testing the Application

### Tourist Flow:
1. Visit http://localhost:3000
2. Click "Get Started as Tourist"
3. Sign up with any email/password (demo mode)
4. Explore the dashboard, map, SOS, and gallery features

### Police Flow:
1. Visit http://localhost:3000
2. Click "Police Login"
3. Login with any email/password (demo mode)
4. Manage SOS alerts, danger zones, and view tourist IDs

## Features to Test

### ✅ Geo-Fencing:
- Enable location access
- Visit Map & Safety page
- See danger zones on map
- Get alerts when entering danger zones

### ✅ SOS Feature:
- Click SOS button
- Alert is sent to police dashboard
- Works even in offline mode

### ✅ Blockchain Digital ID:
- Sign up as tourist creates a digital ID
- View your ID in police dashboard (IDs section)

### ✅ Danger Zones:
- Login as police
- Create/edit/delete danger zones
- Zones appear on tourist map

## Troubleshooting

### Issue: Maps not loading
**Solution**: Add Google Maps API key to `.env.local` or app will use OpenStreetMap fallback

### Issue: Authentication not working
**Solution**: Check browser cookies are enabled. The app uses cookies for session management.

### Issue: Location not working
**Solution**: Enable location permissions in your browser settings.

### Issue: Build errors
**Solution**: 
```bash
rm -rf node_modules .next
npm install
npm run dev
```

## Production Deployment

### Vercel (Recommended)
1. Push code to GitHub
2. Import project in Vercel
3. Add environment variables
4. Deploy!

### Other Platforms
- Follow Next.js deployment guides
- Ensure environment variables are set
- Build command: `npm run build`
- Start command: `npm start`

## Security Notes

⚠️ **Important for Production:**
- Change JWT_SECRET to a strong random string
- Use Firebase Authentication instead of demo auth
- Implement proper database (Firestore/Supabase)
- Enable HTTPS
- Add rate limiting for API routes
- Implement proper error handling

## Support

For issues or questions, refer to:
- Next.js Documentation: https://nextjs.org/docs
- Tailwind CSS: https://tailwindcss.com/docs
- Firebase: https://firebase.google.com/docs


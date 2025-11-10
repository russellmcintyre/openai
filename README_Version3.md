# Dark Dates — Gamified Tinder-Style Personality Assessment

A playful Tinder-style web app that secretly assesses dark personality traits (Machiavellianism, narcissism, psychopathy) and Big Five/OCEAN traits based on user choices in profile setup and swiping.

**Features**
- Fun dating profile builder
- Swipe game (like/dislike fictional profiles)
- Surprising psychology-based result screen
- User authentication (email/password)
- Results retention and summary dashboard
- Admin dashboard to review all results

## Tech

- **Frontend:** React + Tailwind CSS
- **Backend:** Node.js + Express + JWT Auth
- **Database:** MongoDB (Mongoose ORM)

## Local Dev

1. Clone this repo
2. In `/server`, setup `.env` with:
   ```
   DB_URI=your_mongodb_uri
   JWT_SECRET=changethis
   ```
   
3. Install deps & start API:
   ```
   cd server
   npm install
   npm run dev
   ```
4. In `/client`:
   ```
   npm install
   npm start
   ```
   App is at http://localhost:3000

---
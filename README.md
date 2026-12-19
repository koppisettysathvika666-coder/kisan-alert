# 🌾 Kisan Alert – AI-Powered Multilingual Smart Farming Assistant

## About the Project
Kisan Alert is an AI-powered smart farming platform designed to help Indian farmers monitor crop health, detect plant diseases, predict pest risks and receive reliable agricultural recommendations.

The application combines Artificial Intelligence, weather data, agricultural knowledge and multilingual assistance to support better farming decisions.

## Key Features

- **AI Disease Detection:** Upload crop leaf images to identify possible plant diseases.
- **Pest Risk Prediction:** Predict risks for Rice Yellow Stem Borer and Fall Armyworm using weather-based Growing Degree Day (GDD) calculations.
- **Weather Monitoring:** Access current weather conditions and forecasts.
- **Smart Irrigation:** Get irrigation recommendations based on weather and crop requirements.
- **Crop Recommendations:** Receive crop suggestions based on soil and environmental conditions.
- **Multilingual Support:** Farmer assistance in English, Telugu and Hindi.
- **Voice Assistant:** Interact with the application using voice.
- **Official Agricultural References:** Provide agricultural information with references to ICAR, ANGRAU and government agricultural portals.
- **Low-Confidence Handling:** Request another photograph when disease identification is uncertain.

## Technology Stack

**Frontend**
- React
- TypeScript
- Tailwind CSS
- Vite
- Leaflet Maps

**Backend**
- Node.js
- Express.js
- TypeScript

**AI and Data**
- Google Gemini AI
- Weather API
- Growing Degree Day calculations

**Database and Storage**
- Firebase Authentication
- Firebase Firestore
- Firebase Storage

## Project Structure

```text
kisan-alert/
├── api/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   └── services/
│   ├── scripts/
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── firebase/
│   │   ├── locales/
│   │   └── pages/
│   └── package.json
├── firebase.json
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd kisan-alert
```

### 2. Install Dependencies

```bash
cd backend
npm install
```

```bash
cd ../frontend
npm install
```

### 3. Configure Environment Variables

Create `.env` files using the provided `.env.example` files in the backend and frontend directories.

Add the required API keys and Firebase configuration.

### 4. Run the Application

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

## Project Objective

To empower farmers with accessible AI-powered agricultural assistance, early pest-risk warnings, crop disease identification and reliable farming information.

## Hackathon

Developed for **HackWithAditya 2026 – National Level 48-Hour Hackathon**, Department of Technical Training, Aditya University.

## Future Scope

- Improve disease detection using a validated machine-learning model.
- Expand crop and pest coverage.
- Integrate regional agricultural advisories.
- Improve weather-based pest forecasting.
- Support more Indian languages.

## Official Agricultural References

- ICAR: https://icar.org.in/
- ANGRAU: https://angrau.ac.in/
- ICAR-NRIIPM: https://nriipm.res.in/
- India Meteorological Department: https://mausam.imd.gov.in/

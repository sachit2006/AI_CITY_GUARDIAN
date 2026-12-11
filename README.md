<div align="center">
  <br />
  <h1>🚨 AI City Guardian 🚨</h1>
  <h3>Intelligent Emergency Response Command Center</h3>
  <br />
  
  [![Live Demo](https://img.shields.io/badge/Live_Demo-smartaithon.onrender.com-blue?style=for-the-badge&logo=render)](https://smartaithon.onrender.com/command)
  [![Tech Stack: React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
  [![Tech Stack: Express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)](https://expressjs.com/)
  [![Tech Stack: Three.js](https://img.shields.io/badge/ThreeJs-black?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
  [![Tech Stack: PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
</div>

<br />

AI City Guardian is a next-generation intelligent command center built to manage city-wide emergency responses in real-time. It features a highly interactive 3D interface, data-driven resource allocation, and predictive risk zoning to help emergency personnel respond faster and save lives.

## ✨ Key Features

- **🌐 3D Command Interface:** Interactive real-time spatial mapping powered by React Three Fiber and Three.js.
- **🚨 Incident Management:** Live tracking, categorization, and updates for ongoing city emergencies.
- **🚑 Resource Allocation:** Smart dispatching and management of emergency units and hospital capacities.
- **📍 Predictive Risk Zones:** Identifies and maps high-risk sectors within the city based on incoming data.
- **📱 Citizen Reporting:** Endpoint capabilities to receive and process real-time citizen-reported incidents.
- **📊 Real-time Auditing & Analytics:** Full optimization history and system auditing.

## 🛠️ Technology Stack

**Frontend Interface:**
* **Framework:** React 18 & Vite
* **Styling:** Tailwind CSS, Framer Motion, GSAP
* **3D Rendering:** Three.js, React Three Fiber, Drei
* **State Management:** Zustand
* **Routing:** React Router 6
* **Icons:** Lucide React

**Backend System:**
* **Environment:** Node.js, Express
* **Database:** PostgreSQL (pg)
* **API Architecture:** RESTful APIs

**Deployment:**
* **Platform:** Render

## 🚦 Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) (v18+) and [PostgreSQL](https://www.postgresql.org/) installed on your machine.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/ai-city-guardian.git
   cd ai-city-guardian/smartaithon
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the `smartaithon` directory and add your PostgreSQL connection string and any other required variables:
   ```env
   PORT=5000
   DATABASE_URL=postgres://user:password@localhost:5432/ai_city_guardian
   ```

4. **Initialize and Seed the Database:**
   ```bash
   npm run db:init
   npm run db:seed
   ```

## 🚀 Running the Application

### Development Mode

To run both the frontend and backend simultaneously for development:

**Start the Frontend:**
```bash
npm run dev
```

**Start the Backend API:**
```bash
npm run server
```

### Production Build

To build the frontend for production:
```bash
npm run build
```
Once built, starting the server (`npm run server`) will automatically serve the built static files from the `/dist` directory.

## 🌍 API Endpoints

The backend provides several core REST endpoints:
- `GET /api/health` - System health check
- `GET /api/incidents` - Active incident tracking
- `GET /api/resources` - Available emergency units and resources
- `GET /api/hospitals` - Hospital network status
- `GET /api/risk-zones` - High-risk geographical mapping
- `POST /api/citizen-reports` - Submit new emergencies

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](#) if you want to contribute.

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

---
<div align="center">
  <i>Built to make cities smarter and safer.</i>
</div>

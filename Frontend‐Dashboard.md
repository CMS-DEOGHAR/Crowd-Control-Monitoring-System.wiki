# 🖥️ Frontend Authority Dashboard
**Lead:** Minu & Anupriya

This is the control center for temple authorities and police personnel. It must be clean, fast, and highly responsive.

## ⚙️ Tech Stack
* **Framework:** React.js powered by Vite
* **Styling:** Tailwind CSS (for rapid, modern UI development)
* **Real-time Client:** `socket.io-client`
* **Charts:** Chart.js or Recharts (for crowd trend graphs)

## 🎨 UI Components Needed
1. **Live Camera Feed Component:** A low-latency video player to show the AI-annotated stream.
2. **Metrics Cards:** Large, readable numbers showing `Total Entries`, `Total Exits`, and `Live Inside`.
3. **Alert Banner:** A dynamic component that turns RED and plays a warning sound if the crowd exceeds the safety limit.
4. **Historical Graph:** A line chart showing crowd density trends over the last few hours.

## 🚀 Setup Instructions
1. Navigate to the frontend directory: `cd frontend`
2. Install dependencies: `npm install`
3. Start dev server: `npm run dev`
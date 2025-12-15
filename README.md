<div align="center">

# 📊 Real-Time Sensor Dashboard

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://socket.io)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://chartjs.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**A lightweight real-time sensor visualization dashboard with WebSocket streaming.**

*Socket.io • Chart.js • Simulated sensors • Interactive charts*

![Dashboard Preview](dashboard.png)

</div>

---

## 📋 Overview

A minimal yet powerful real-time dashboard that simulates temperature sensor data and displays it dynamically using WebSocket communication. Ideal for showcasing real-time data visualization, backend-to-client communication, and fundamental IoT dashboard concepts.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **⚡ Real-time Updates** | Live data streaming via Socket.io |
| **📈 Interactive Charts** | Dynamic Chart.js visualization |
| **🔄 Chart Reset** | One-click data reset functionality |
| **🎯 Minimal Setup** | Quick local deployment |
| **📦 Lightweight** | No database required |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Backend["🖥️ Node.js Server"]
        SIM[Temperature<br/>Simulator]
        EXPRESS[Express.js]
        SOCKET[Socket.io<br/>Server]
    end

    subgraph Frontend["🌐 Web Browser"]
        HTML[HTML Interface]
        CHART[Chart.js]
        CLIENT[Socket.io<br/>Client]
    end

    SIM -->|Every 1s| SOCKET
    SOCKET <-->|WebSocket| CLIENT
    CLIENT --> CHART
    EXPRESS --> HTML
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) | Server runtime |
| **Web Framework** | ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) | Static file serving |
| **Real-time** | ![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white) | WebSocket communication |
| **Visualization** | ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white) | Interactive charts |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | User interface |

---

## 🚀 Quick Start

### Prerequisites

- Node.js v14+
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/surbalo1/sensor-dashboard.git
cd sensor-dashboard

# Install dependencies
npm install

# Start the server
node server.js
```

### 🌐 Access

Open your browser and navigate to:
```
http://localhost:3000
```

---

## 📁 Project Structure

```
sensor-dashboard/
├── 📄 server.js        # Node.js backend with Socket.io
├── 📁 public/          # Static frontend files
│   ├── index.html      # Dashboard interface
│   └── app.js          # Chart.js & Socket.io client
├── 📸 dashboard.png    # Screenshot
├── 📄 package.json     # Dependencies
└── 📄 README.md        # Documentation
```

---

## ⚙️ How It Works

1. **Server** generates random temperature values every second
2. **Socket.io** broadcasts data to all connected clients
3. **Chart.js** renders the data as a real-time line chart
4. **Reset button** clears the chart and restarts data collection

### Data Flow

```
[Simulator] → temp: 23.5°C → [Socket.io Server] → WebSocket → [Browser] → [Chart.js]
```

---

## 🔧 Customization

### Change Update Interval

In `server.js`:
```javascript
setInterval(() => {
  // Generate and emit data
}, 1000);  // Change to desired interval in ms
```

### Add More Sensors

Extend the data emission to include humidity, pressure, etc.:
```javascript
socket.emit('sensorData', {
  temperature: getRandomTemp(),
  humidity: getRandomHumidity(),
  pressure: getRandomPressure()
});
```

---

## 🏭 Use Cases

- 🌡️ **IoT Prototyping** - Test dashboard concepts
- 📊 **Real-time Monitoring** - Learn WebSocket patterns
- 🎓 **Education** - Demonstrate client-server communication
- 🔧 **Templates** - Starting point for sensor projects

---

## 📝 Notes

- Sensor data is **simulated** for demonstration
- Currently implements **temperature only**
- Easily extendable for additional sensors

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file.

---

<div align="center">

**Built with ❤️ for IoT enthusiasts**

[![GitHub](https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/surbalo1/sensor-dashboard)

</div>

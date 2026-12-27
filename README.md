# 🌐 MySafeSites — Website Blocker Backend & Safety Engine

> The brain behind MySafeSites — a real-time website safety analysis and blocking API powering the browser extension.

---

## 🧠 What is this?

**MySafeSites Backend** is a cloud-based system that:

* 🔍 Analyzes URLs for malicious behavior
* 📊 Assigns a **risk score (maliciousScore)**
* 🚫 Maintains a centralized **blocklist**
* 🔄 Syncs with browser extensions in real-time

It acts as the **decision engine** for detecting and stopping unsafe websites before users interact with them.

---

## ⚙️ Core Features

### 🔍 Real-Time URL Safety Analysis

* Accepts any URL
* Evaluates risk factors
* Returns:

  * `danger` (boolean)
  * `maliciousScore` (0–100)
  * `message` (reason)

---

### 🚫 Dynamic Blocklist System

* Centralized domain management
* Syncs with extensions automatically
* Enables instant blocking across all users

---

### ⚡ Optimized for Speed

* Lightweight API responses
* Designed for real-time browser usage
* Works with extension-side caching

---

### 🌍 Cloud-Native Architecture

* Hosted on **Vercel**
* Scalable and serverless
* Low latency for global access

---

## 🏗️ System Architecture

```id="arch1"
User Browser (Extension)
        ↓
background.js
        ↓
POST /api/safety
        ↓
Backend Analysis Engine
        ↓
Response:
{ danger, maliciousScore, message }
        ↓
Extension Decision:
Block / Allow / Warn
```

---

## 🔌 API Endpoints

### 1. 🔍 Safety Check

```http id="api1"
POST /api/safety
```

#### Request

```json id="api2"
{
  "url": "https://example.com"
}
```

#### Response

```json id="api3"
{
  "danger": true,
  "maliciousScore": 78,
  "message": "Phishing or suspicious behavior detected"
}
```

---

### 2. 🚫 Blocklist Sync

```http id="api4"
GET /api/blocklist
```

#### Response

```json id="api5"
{
  "sites": [
    { "domain": "example.com" },
    { "domain": "malicious-site.xyz" }
  ]
}
```

---

## 🧩 How It Works

1. Extension sends visited URL
2. Backend analyzes domain
3. Returns risk score
4. Extension decides:

   * ✅ Safe → show badge
   * ⚠️ Suspicious → warn user
   * ❌ Dangerous → block page

---



## 🔐 Security Philosophy

* Minimal data collection (URL only)
* No personal tracking
* Stateless API design
* Built for **privacy-first security**

---

## 📁 Project Structure (Typical)

```id="struct1"
├── api/
│   ├── safety.js       # Risk analysis logic
│   ├── blocklist.js    # Blocked domains endpoint
├── utils/
│   ├── scoring.js      # Malicious score logic
│   ├── filters.js      # Domain checks
├── config/
│   ├── constants.js
├── package.json
```

---

## 🚀 Deployment

### Vercel Deployment

```bash id="deploy1"
npm install
vercel deploy
```

* Automatically creates:

  * `/api/safety`
  * `/api/blocklist`

---

## 🔗 Integration (Extension)

This backend is designed to work with:

👉 MySafeSites Chrome Extension

* Calls `/api/safety` on page load
* Syncs `/api/blocklist`
* Uses results to block malicious sites

---

## 🧪 Example Flow

```id="flow1"
User visits: phishing-site.com
        ↓
API returns score: 85
        ↓
Extension blocks page instantly
```

---

## 📈 Future Enhancements

* 🤖 AI/ML-based threat detection
* 🧠 Heuristic + pattern analysis
* 📊 Admin dashboard
* 🌐 Community-reported threats
* 🔐 Authentication & user profiles

---

## 🤝 Contributing

We welcome contributions!

* Improve detection logic
* Add new threat rules
* Optimize performance

---

## 📄 License

MIT License

---

## 👨‍💻 Author

Built by **@prn9v**

## 🚀 Currently Leveling Up

- Advanced Data Structures & Algorithms
- System Design and Distributed Systems
- Java, Spring Boot & Microservices
- Backend Engineering with NestJS
- Generative AI, RAG & AI Agents
- Cloud Infrastructure and DevOps

---

## 💡 Vision

> The internet is not inherently safe — but your browsing experience can be.

MySafeSites aims to evolve into a **real-time security layer for everyday users**, combining simplicity with powerful protection.

---

## ⭐ Support

If you like this project:

* ⭐ Star the repo
* 🛠️ Contribute
* 🧠 Share ideas

---

> “Security shouldn’t be optional.” 🛡️

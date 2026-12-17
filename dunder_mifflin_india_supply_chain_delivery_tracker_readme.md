# Dunder Mifflin India | Supply Chain & Delivery Tracker

A full-featured, single-file logistics dashboard and fleet tracking portal built for **Dunder Mifflin India** (Bengaluru Central Hub). It combines interactive **Google Maps** & **Leaflet.js** route visualization, live GPS tracking, unique `DM-IND` tracking ID generation, role-based authentication, an **Admin Command Block**, and a built-in **Project Source Files Viewer** containing a ready-to-run Node.js/Express backend.

---

## Features

### 1. Authentication & Access Control
- **Dedicated Sign-In / Sign-Up Landing Page** with role-based access (`Admin` / `User`).
- **One-Click Demo Admin Login**:
  - **Email:** `michael@dundermifflin.com`
  - **Password:** `paper123`
- **Safe Storage Fallback**: Automatically falls back to an in-memory store if browser `localStorage` is restricted.
- **Protected Default Admin**: Prevents accidental deletion or demotion of the primary admin account.

### 2. Interactive Hero Slider & KPI Dashboard
- Auto-advancing 3-slide logistics banner highlighting the Bengaluru Central Hub, Regional Fleet Network, and 99.4% On-Time SLA.
- Live KPI stat cards tracking **Saved Tracking IDs**, **In Transit**, **Delivered**, and **Registered Accounts**.

### 3. Pan-India Route Planner & Dispatch Generator
- **Preset India Branch Routes**:
  | Origin Hub | Destination Branch | Distance |
  | :--- | :--- | :--- |
  | Bengaluru (Gnana Bharathi), KA | Mumbai Branch, MH | `984 km` |
  | New Delhi Hub, DL | Bengaluru Hub, KA | `2,175 km` |
  | Chennai Port Hub, TN | Hyderabad Branch, TS | `627 km` |
  | Kolkata Hub, WB | New Delhi Hub, DL | `1,533 km` |
  | Bengaluru Hub, KA | Pune Branch, MH | `842 km` |
  | Gnana Bharathi, BLR | Kempegowda International Airport, BLR | `42 km` |
- **Custom City Resolution**: Supports custom starting and ending points across major Indian cities using built-in coordinate lookup and Haversine distance estimation.
- **Tracking ID Generator**: Generates unique `DM-IND-XXXX` tracking IDs, saves them to history, and immediately plots the route on the map.

### 4. Google Maps & Live GPS Tracker
- **Multi-Layer Leaflet Map** powered by Google Maps tile layers:
  - Google Streets
  - Google Satellite
  - Google Hybrid
  - Google Terrain
- **Google Maps Embed Toggle**: Switch seamlessly between the interactive Leaflet route map and an embedded Google Maps iframe.
- **Live GPS Tracking**: Uses the browser Geolocation API (`watchPosition`) to display your real-time coordinates, accuracy radius, timestamp, and a direct "Open in Google Maps" link.
- **Animated Delivery Truck**: Real-time truck marker animating along the active route polyline with Pause/Resume controls.

### 5. Clickable Tracking Records Table
- Search and filter shipments by Tracking ID, origin, or destination.
- Click any row or Tracking ID pill to highlight it and immediately load its route on the map.

### 6. Admin Command Block
- **Admin KPIs**: Total Trackings, Active/In Transit, Delivered, and Registered Users.
- **Quick Dispatch Form**: Create and dispatch new `DM-IND` shipments directly from the admin panel.
- **Inline Editing**: Update shipment statuses (`In Transit`, `Dispatched`, `Out for Delivery`, `Delivered`, `Delayed`) and vehicle/driver names inline with instant persistence.
- **User Management Panel**: Promote users to Admin, demote Admins to User, or remove non-default accounts.
- **Data Utilities**: Export all tracking records to **CSV**, reset demo data, or clear all records with inline confirmation.

### 7. Built-in Project Source Viewer
- Accessible via the **Project Files** button in the header.
- View and copy `index.html`, `style.css`, `app.js`, `server.js`, and `package.json` directly from the app.

---

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript, Font Awesome 6
- **Mapping:** Leaflet.js `1.9.4`, Google Maps Tile Layers & Iframe Embed, Browser Geolocation API
- **Backend (Included in Source Viewer):** Node.js, Express `^4.19.2`, CORS `^2.8.5`

---

## Getting Started

### Option 1: Zero-Build Frontend (Recommended for Quick Demo)
1. Open `dunder_mifflin_supply_chain_delivery_tracker (5).html` directly in any modern web browser.
2. Click **Fill & Sign In as Demo User** or log in with `michael@dundermifflin.com` / `paper123`.

### Option 2: Run with the Included Node.js / Express Backend
1. Click **Project Files** in the top navigation bar of the app.
2. Copy the files (`index.html`, `style.css`, `app.js`, `server.js`, `package.json`) into a new local folder.
3. Install dependencies and start the server:
   ```bash
   npm install
   npm start
   ```
4. Open `http://localhost:3000` in your browser.

---

## API Endpoints (`server.js`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/register` | Create a new user account |
| `POST` | `/api/login` | Authenticate an existing user |
| `GET` | `/api/tracking` | Retrieve all saved `DM-IND` tracking records |
| `POST` | `/api/tracking` | Create and store a new tracking record |
| `PATCH` | `/api/admin/tracking/:id` | Update shipment status or vehicle/driver |
| `DELETE` | `/api/admin/tracking/:id` | Delete a tracking record by ID |
| `GET` | `/api/admin/users` | List all registered users (passwords excluded) |

---

## License

© 2026 Dunder Mifflin Paper Company, Inc. — India Logistics Division.
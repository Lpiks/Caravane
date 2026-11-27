# Kouini Caravane — Interactive 3D Parametric Vehicle Studio & Fleet OS

<p align="center">
  <img src="https://img.shields.io/badge/3D_Engine-React_Three_Fiber-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/WebGL-Three.js_r160-049EF4?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Frontend-Next.js_14_React_19-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/State-Zustand_Reactive-443E38?style=for-the-badge&logo=react&logoColor=white" alt="Zustand" />
  <img src="https://img.shields.io/badge/Backend-Node.js_Express-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Database-MongoDB_Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/PDF_Engine-jsPDF_Automated_BOM-E11D48?style=for-the-badge" alt="jsPDF" />
</p>

---

## Executive Summary

**Kouini Caravane** is an interactive, WebGL-powered 3D vehicle customization studio, digital showroom, and manufacturing fleet management platform built for custom overland expedition vehicles and camper van conversions.

Unlike standard e-commerce configurators reliant on heavy, pre-baked `.gltf` or `.glb` 3D files, Kouini Caravane implements a **100% procedural parametric 3D geometry engine** built directly in **React Three Fiber (R3F)** and **Three.js**. Every chassis, bulkhead, interior partition, modular furniture element, and roof-rack accessory is computed and rendered in real-time using mathematical primitives. This guarantees zero 3D model download wait times, sub-second scene transitions, and instant adaptation to arbitrary chassis dimensions (Mercedes Sprinter, Ford Transit, Iveco Daily).

---

## System Architecture

```mermaid
flowchart TD
    subgraph WebGLViewport["🎨 WebGL 3D Studio (React Three Fiber • Three.js)"]
        SceneGraph["Dynamic 3D Scene Graph (Canvas & OrbitControls)"]
        ParametricMesh["Procedural Geometry Generator (Chassis & Part Primitives)"]
        LightingRig["Environment Rig (Day/Night HDR, Headlights, Shadow Maps)"]
        SnapGrid["3D Bounding-Box Grid Snapping & Collision Detection"]
    end

    subgraph ClientUI["⚡ Next.js 14 Frontend Cockpit"]
        Showroom["Interactive 3D Showroom & Category Walkthrough"]
        Customizer["Customizer Toolbar (Chassis, Layouts, Materials)"]
        BOMGenerator["Automated PDF Bill of Materials (jsPDF Engine)"]
        ReactiveStore["Zustand Physics & Specification State Store"]
    end

    subgraph BackendGateway["🛡️ Express 5 API & Services"]
        Auth["Admin JWT Security & RBAC (Bcrypt)"]
        CatalogAPI["Chassis & Modular Parts Registry"]
        SubmissionAPI["Client Customization & Lead Ingestion"]
        FleetAPI["Showroom Inventory & Expedition Fleet Engine"]
    end

    subgraph Persistence["💾 Persistence Layer"]
        MongoDB[("MongoDB Atlas (Mongoose ODM)")]
    end

    WebGLViewport <--> ReactiveStore
    ClientUI <--> ReactiveStore
    ClientUI -->|"REST API (HTTPS)"| BackendGateway
    BackendGateway <--> Persistence
```

---

## Core Technical & Mathematical Innovations

### 1. 100% Procedural Parametric 3D Engine
* **Asset-Free Geometry:** The 3D studio generates vehicle chassis and interior layouts mathematically without external 3D meshes. Wall thicknesses, wheel wells, roof curvature, window cutouts, and door frames scale programmatically based on real manufacturer blueprints ($L_1H_1$ to $L_4H_3$).
* **Modular Volumetric Snapping:** Interior furniture (berths, modular kitchen galleys, wet baths, solar battery banks) dynamically align and snap to internal floor grids with collision boundary checks.
* **Real-time Vehicle Physics Telemetry:**
  * Dynamic center-of-gravity and gross axle weight distribution calculations.
  * Real-time calculation of fresh/grey water tank capacities ($L$) and battery autonomy ($kWh$ / solar panel surface wattage).
  * Winterization rating estimation based on wall insulation thickness and window surface ratios.

### 2. High-Fidelity 3D Showroom & Lighting Architecture
* **Cinematic Lighting Shaders:** Real-time day-to-night environment transitions, procedural starfields, and directional spotlights simulating functioning vehicle headlights and interior ambient LED strips.
* **Vertical Scroll-Snapped Navigation:** Smooth orthographic-to-orbital camera interpolation using **Framer Motion** and **GSAP**, allowing visitors to transition smoothly between vehicle exterior showcases and interior walk-throughs.

### 3. Automated PDF Engineering Bill of Materials (BOM)
* **Single-Click Production Export:** Direct client-side generation of high-resolution, multi-page technical specification sheets via **jsPDF** and **html2canvas**.
* **Factory Execution Data:** Includes chosen chassis code, exact component coordinates, estimated unladen weight, electrical/plumbing schematics, and itemized material cost breakdowns for workshop fabrication.

### 4. Admin Fleet Management & Primitive Designer
* **Interactive Chassis Builder:** Allows shop administrators to adjust wheelbase, track width, interior height, and overhang dimensions via live sliders without writing code.
* **Lead & Spec Inbox:** Centralized management of submitted customer build configurations with exportable fabrication dossiers.

---

## Project Structure

```text
Kouini Caravane/
├── client/                      # Next.js Frontend Application
│   ├── src/
│   │   ├── app/                 # Next.js Pages (Showroom, Studio, Admin)
│   │   ├── components/
│   │   │   ├── 3d/              # React Three Fiber Canvas, Primitives, Lighting
│   │   │   ├── studio/          # Modular placement controls, telemetry HUD
│   │   │   └── ui/              # Bespoke UI controls, modals, sliders
│   │   ├── store/               # Zustand state stores (scene, vehicle, BOM)
│   │   └── utils/               # jsPDF exporter, procedural math helpers
│   ├── .env.example             # Client environment blueprint
│   └── package.json
│
├── server/                      # Express API Backend
│   ├── src/
│   │   ├── config/              # MongoDB connection pool
│   │   ├── controllers/         # Vehicle, Chassis, and Submission controllers
│   │   ├── models/              # Mongoose Schemas (Vehicle, BuildSubmission)
│   │   └── routes/              # Express REST routing
│   ├── update_chassis_pro.js    # DB migration for procedural chassis blueprints
│   ├── .env.example             # Backend environment blueprint
│   └── package.json
```

---

## Quickstart & Local Development

### Prerequisites
* **Node.js** >= 18.0.0
* **MongoDB** (Local instance or MongoDB Atlas connection string)

### 1. Backend Server Setup
```bash
cd server
npm install

# Configure environment variables
cp .env.example .env

# Run database seed to populate procedural chassis dimensions
node update_chassis_pro.js

# Start backend server
npm run dev
# Server boots on http://localhost:5000
```

### 2. Next.js Frontend Setup
```bash
cd ../client
npm install

# Configure environment variables
cp .env.example .env.local

# Launch development server
npm run dev
# Frontend boots on http://localhost:3000
```

---

## Deployment Blueprint

* **Frontend (Vercel):** Root directory `client`, framework preset `Next.js`, environment variable `NEXT_PUBLIC_API_URL`.
* **Backend (VPS / Render):** Root directory `server`, build command `npm install`, start command `node src/server.js`, environment variables `MONGODB_URI`, `PORT`, `JWT_SECRET`, `CLIENT_URL`.

---

## Author & Engineering Credits

Architected and developed by **Abdelhadi Hammaz** ([@Lpiks](https://github.com/Lpiks))  
*Senior Full-Stack & Systems Engineer • Co-founder, Stepping Stones Agency*

Distributed under the **ISC License**.

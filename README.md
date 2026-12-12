# Project Better

A free, high-performance, browser-based 3D voxel sandbox game built with React, TypeScript, and Three.js—specifically engineered to run at 60–120 FPS on low-end school Chromebooks.

**Live Game:** [better.ultimatepowerresources.com](https://better.ultimatepowerresources.com)




**Alternate game URL:** [better-sandbox.firebaseapp.com](https://better-sandbox.firebaseapp.com)

---

## Features

* **Chromebook-First 3D Engine (`src/engine/`):**
  * Pure TypeScript Three.js render loop completely decoupled from React's render cycle.
  * **Greedy Meshing** to merge adjacent identical block faces and minimize GPU draw calls.
  * Fast Voxel Traversal (DDA) raycasting for block placement and breaking, paired with AABB player collision physics.
  * **Trackpad Mode** support for playing comfortably without a dedicated gaming mouse.
  * Local world persistence via **IndexedDB** so worlds save without exhausting cloud database quotas.
* **Accounts & Progression (`src/firebase/`):**
  * Sign in with **Google**, **Microsoft**, or play instantly as an **Anonymous Guest**.
  * Real-time **BetterCoins** economy synced via Cloud Firestore.
  * **Store**, **Dressing Room**, and **Inbox** rewards system.
* **World Customization:**
  * Procedural terrain generation with customizable seeds, Flat World mode, Bonus Chests, Keep Inventory, and day/night cycles.

---

## Tech Stack

* **Frontend:** React, TypeScript, Vite, Tailwind CSS
* **3D & Audio:** Three.js, Howler.js
* **State & Local Storage:** Zustand, IndexedDB
* **Backend & Hosting:** Firebase Authentication, Cloud Firestore, Firebase Hosting

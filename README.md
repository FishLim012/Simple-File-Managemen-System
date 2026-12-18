# Cloud Notes — Simple File & Note Management System

**Live Demo:** https://simple-file-managemen-system.vercel.app/  
*(Note: The backend runs on Render's free tier, so the first request may take 30–60 seconds to wake up.)*

A full-stack note management app built with **Spring Boot + H2** (backend) and **Vue 3 + Vite + Tailwind CSS** (frontend) for the **SuDu AI** pre-interview task.

## Features

- **CRUD & Persistence**: Create, edit, and delete notes via REST API (`/api/notes`) with file-based H2 storage.
- **Folders, Favorites & Search**: Custom folders (auto-moving notes to `General` on deletion), favorites, and real-time search.
- **Rich-Text Editor**: Bold, underline, strikethrough, toggleable highlight, bullet lists, and left/center/right alignment.
- **Stickers & Card Covers**: Draggable, resizable, rotatable image stickers and custom card cover photos.
- **Interactive UI**: Collapsible arc folder wheel, arched card carousel (scroll, drag, arrow keys), **hold-to-reorder** (`localStorage`), and **drag-to-folder**.

## How to Run

**1. Backend (Spring Boot — port `8080`)**
```bash
./mvnw spring-boot:run
# Windows PowerShell: .\mvnw.cmd spring-boot:run
```
*(Auto-creates a clean H2 database at `./data/notesdb` on first run.)*

**2. Frontend (Vue 3 + Vite)**
```bash
cd notes-frontend
npm install
npm run dev
```
Open the local Vite URL in your browser (usually `http://localhost:5173`).

---

##  AI Collaboration & Development Process

I owned the backend, feature decisions, and final testing, while using **Gemini** (core features & debugging) and **Claude** (UI redesign) as collaborators.

- **Pragmatic Scope & UX Cuts (Gemini):** Stored rich-text HTML, sticker transforms (`imagesJson`), and covers in H2 `CLOB` fields to keep the backend simple. Built and then **removed** a canvas drawing mode after testing showed it cluttered the toolbar, fixed highlight toggling, and corrected unintended centered text.
- **UI Redesign from My Sketch (Claude):** Gave Claude my working `App.vue` and a hand-drawn sketch (arched cards + collapsible folder wheel) while locking the backend API unchanged. Reviewed and kept its extra safeguards: unsaved-changes confirmation, folder-delete confirmation, and `DOMParser` instead of `innerHTML` for search previews.
- **Iterative Refinement After Testing (Claude):** After running the first redesign with my real notes, I requested four fixes—widening/centering the arch when folders collapse, shrinking the menu button (`60px` → `42px`), auto-closing the editor after `Create Note`, and adding press-and-hold (`~0.3s`) drag reordering and folder moves.

> **Known Limitations:** Note order is stored in browser `localStorage` (no `order` field in the DB), so it is per-browser; folder changes persist to H2. Auto-expanding the folder wheel on drag and edge-scrolling were not covered by automated headless tests.

---

##  Repo Hygiene

Removed unused `HelloWorld.vue` and ignored `notes-frontend/node_modules/`, `notes-frontend/dist/`, `target/`, and `data/` via `.gitignore`.

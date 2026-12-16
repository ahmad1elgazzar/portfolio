# Project Constitution — Ahmed Elgazar Portfolio & Platform (`GEMINI.md`)

## 1. Identity, Brand & Owner Profile
- **Owner Name:** أحمد الجزار | Ahmed Elgazar
- **Primary Positioning:** Dual-specialty creative director & technologist combining **Book & Curriculum Design** with **Web & Mobile App Development**.
- **Core Tagline / Bio (Arabic):** نصمم الكتاب والمذكرة من الغلاف وحتى الإخراج الطباعي، ونبني لها المنصة التعليمية والتطبيق المتكامل بهوية بصرية موحدة.
- **Official Brand Logo vs Personal Portrait (Strict Separation):**
  - **Brand Logo Mark (`public/assets/brand/logo-mark.svg`, PNG fallback `logo-mark.png` & OG `logo-og.jpg`):** Used for Browser SVG Favicon, Apple Touch Icon, Open Graph (`og:image`), Header emblem, Footer emblem, `/admin` dashboard header, and the scroll-driven vector **KineticBrandBackground**.
  - **Personal Portrait (`public/assets/portrait/ahmed-elgazar-portrait.jpg`):** Used exclusively in the Hero Director Card (`TheaterHero`).

## 2. Language & RTL Direction Rules
- The entire user-facing website MUST be in natural, refined **Arabic** (`<html lang="ar" dir="rtl">`).
- All layouts, grids, carousels, directional chevrons, margins, and dialogs MUST natively respect RTL flow.
- Keep code, file names, component names, TypeScript interfaces, and CSS tokens clean and written in English.

## 3. Visual Direction: "Editorial Luxury" (Light & Dark Harmonized)
- **Light Mode (Warm Editorial Ivory + Embossed Paper Seal):** `#F8F7F4` background, letterpress cotton card stock (`.luxury-glass-card`), `#E2DFD7` borders, `#0F172A` navy ink, `#475569` muted text, `#C59B27` matte gold, `#064E3B` deep emerald, plus blind-embossed paper emblem that turns gilded under the cursor lens.
- **Dark Mode (Obsidian Studio + Frosted Liquid Glass + Hidden Blueprint Reveal):** `#090C12` background, translucent frosted glass cards (`.luxury-glass-card`), `#F4F1EA` warm ivory text, `#D4AF37` matte gold, `#10B981` emerald, with cursor-revealed architectural blueprint lines and scroll-driven specialty glow (`Gold` on books, `Emerald/Azure` on web & apps).
- **Typography:** `IBM Plex Sans Arabic` (headings) and `Tajawal` (body, line-height `1.75`).
- **Motion & Lighting:** Subtle cursor spotlight adapting to both Light and Dark modes, realistic 3D Coverflow Stage + Grid/Masonry view switcher, and zero cluttered tool badges or progress bars.

## 4. Page Architecture & Showcases
1. **Header:** Official logo + brand wordmark, clean section links (`مسرح التخصصات`, `معرض الأعمال`, `آراء العملاء`, `تواصل معنا`), Dark/Light theme toggle, and WhatsApp CTA.
2. **Theater Hero (`TheaterHero`):** Director Card (portrait + fixed contact details with short-press direct send & long-press auto-copy) + 3 Specialty Gates (`تصميم الكتب والمناهج`, `المواقع والمنصات`, `تطوير التطبيقات`).
3. **Interactive Showcase (`Portfolio3DStage`):** Floating 3D Coverflow Stage (zero duplicate cloning) + View Switcher to Full Grid (3D Books, Browser/Phone Device Frames, Masonry Social Media), plus Protected Canvas Viewers (`BookSpreadModal` with Two-Page Spread & Single-Page mode, `DeviceShowcaseModal`, `LightboxModal`) with subtle watermark (`عينة عرض — أحمد الجزار`).
4. **Client Reviews (`ClientReviewsSection`):** Live WhatsApp message bubbles / uploaded WhatsApp screenshots, project name & category badge, and pre-filled **"اسأل عن سعر أو فكرة"** WhatsApp inquiry button.
5. **Contact & Footer:** Fixed contact constants centralized in `src/config/site.ts`, brand logo footer, and restrained floating WhatsApp action.

## 5. Fixed Contact Details (`src/config/site.ts`)
- **Manager / Owner:** `أحمد الجزار`
- **Phone / WhatsApp:** `+201032419297` (`https://wa.me/201032419297`)
- **Email:** `ahmad1elgazzar@gmail.com` (`mailto:ahmad1elgazzar@gmail.com`)
- **Facebook:** `https://www.facebook.com/profile.php?id=100076337583302&locale=ar_AR`
- **Behance:** `https://www.behance.net/ahmad1elgazzar`

## 6. Firebase Architecture (Official Cloud Backend & Auth)
- **Framework & Env Prefix:** Vite + React + TypeScript (`VITE_FIREBASE_*` environment variables in `.env.local` and Vercel; zero hardcoded API keys in source).
- **Initialization (`src/lib/firebase.ts`):** Reads `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, and `VITE_FIREBASE_APP_ID`.
- **Database & Real-Time Sync (`src/services/portfolioStore.ts` & `src/services/reviewsStore.ts`):**
  - **Primary Cloud Mode:** Cloud Firestore (`portfolio_items` and `client_reviews`) with `onSnapshot` real-time updates + Firebase Storage (`portfolio/...` and `reviews/...`) with client-side WebP/JPEG compression before upload, live upload progress (`uploadBytesResumable`), and automatic Storage cleanup on delete.
  - **Safe Fallback Mode:** When `VITE_FIREBASE_*` keys are missing, falls back gracefully to seed workspace data + IndexedDB local preview with a clear warning banner inside `/admin`.
- **Authentication & Security Rules:**
  - `/admin` is protected by **Firebase Authentication** (`signInWithEmailAndPassword` / `signOut` — zero frontend passwords).
  - `firestore.rules` permits public reads and restricts writes/updates/deletes to authenticated admin sessions (`request.auth != null`) with schema validation.
  - `storage.rules` permits public reads and restricts image uploads (`image/*`, `< 10MB`) and deletes to authenticated users.
  - `vercel.json` preserves SPA rewrites so `/admin` loads directly without 404 errors, plus strict security headers.

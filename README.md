# 🪵 Shilpa-Kala — Digital Portfolio Assistant for Indian Artisans

> *"Your Craft. Your Brand." | "ನಿಮ್ಮ ಕಲೆ. ನಿಮ್ಮ ಬ್ರ್ಯಾಂಡ್."*

---

## 📖 About the App

**Shilpa-Kala** is an Android & iOS app built to empower traditional Indian artisans — wood carvers, Gombe makers, and craft workers from places like **Channapatna** and **Kinnala** in Karnataka — by transforming their ordinary smartphone photos into professional, catalog-ready product images.

The name *Shilpa-Kala* (ಶಿಲ್ಪ ಕಲೆ) means **"The Art of Craft"** in Kannada — a tribute to the centuries-old tradition of Indian artisanship.

---

## 🎯 The Problem We Solve

Skilled artisans produce **world-class handicrafts** — hand-turned wooden toys, intricate Gombe dolls, and carved figurines. But when they photograph these products on WhatsApp to share with city buyers, the photos look **dull, unlit, and unprofessional**.

This makes premium handmade work appear cheap, and artisans lose the ability to charge prices their craft truly deserves.

**Shilpa-Kala fixes this** — no photography training required.

---

## ✨ Key Features

### 📷 Guided Camera
- Full-screen camera interface with a **golden guide frame overlay**
- Pulsing dashed border rectangle with corner markers shows artisans exactly where to place their product
- Visual crosshair for centering
- Simple, distraction-free UI designed for first-time smartphone users

### 🏷️ Automatic Heritage Branding
After every photo, the app automatically applies:
- **"Handmade in Karnataka"** heritage label on a semi-transparent strip
- **Artisan's name and village** embedded directly in the image
- **Wood type / Material** displayed alongside artisan details
- **Price badge** in saffron orange at the top corner
- **Product Name** in bold typography
- **Shilpa-Kala watermark** for brand consistency

### 🖼️ Professional Background
- Subtle vignette effect to draw attention to the product
- Soft gradient overlay for a luxury catalog feel
- All processing done **locally on-device** — no internet needed

### 📤 One-Tap Sharing
- Save branded photos directly to your device gallery (`Pictures/ShilpaKala`)
- Share instantly to **WhatsApp**, **Facebook**, Instagram, or any app via native share sheet

### 🗂️ Branded Gallery
- View all your previously branded photos in a clean grid
- Tap to view full screen, or share from the gallery

---

## 📱 App Flow

```
Launch App
    │
    ▼
Onboarding (first time only)
    │   Enter Artisan Name + Village
    ▼
Camera Screen (Tabs) ◄───────────────┐
    │   Guide frame overlay           │
    │   Capture product photo         │
    ▼                                 │
Product Details (Bottom Sheet)        │
    │   Product Name                  │
    │   Wood Type / Material          │
    │   Price                         │
    ▼                                 │
Branded Photo Preview                 │
    │   Heritage label                │
    │   Price badge                   │
    │   Artisan name + village        │
    ├── Save to Gallery               │
    ├── Share (WhatsApp / Facebook)   │
    └── Retake ───────────────────────┘
```

---

## 🛠️ Technical Stack

| Component | Technology |
|-----------|------------|
| Language | TypeScript |
| Framework | React Native (Expo) |
| Navigation | Expo Router (File-based) |
| Camera | `expo-camera` |
| Image Processing | `react-native-view-shot` + Custom Canvas Components |
| Storage | `expo-media-library` + `expo-file-system` |
| State Management | React Context + AsyncStorage |
| UI Framework | React Native Paper + custom theme |

---

## 🎨 Design Language

Shilpa-Kala's visual identity is rooted in the warmth of Indian craft culture:

| Token | Value | Use |
|-------|-------|-----|
| Primary | `#5C3317` Dark Walnut Brown | Backgrounds, key UI elements |
| Secondary | `#C8960C` Heritage Gold | Accents, borders, watermark |
| Accent | `#FF6B00` Saffron Orange | Price badge, CTA buttons |
| Background | `#FDF6EC` Cream Ivory | Surface elements |
| Text | `#2C1A0E` Deep Espresso | Body text, labels |

---

## 📂 Project Structure

```
shilpa-kala/
├── app/                      # Expo Router Screens
│   ├── (tabs)/               # Tab-based navigation
│   │   ├── index.tsx         # Camera Screen
│   │   ├── gallery.tsx       # Branded Gallery
│   │   └── _layout.tsx       # Tab bar configuration
│   ├── index.tsx             # Onboarding / Splash
│   ├── preview.tsx           # Branded Preview & Sharing
│   └── _layout.tsx           # Root Layout & Theme Provider
├── components/               # UI Components
│   ├── feature/              # Feature-specific (BrandingCanvas, etc.)
│   └── ui/                   # Reusable UI (OverlayView, etc.)
├── constants/                # Theme, Colors, Spacing
├── contexts/                 # ArtisanContext for profile & state
├── services/                 # StorageService for gallery & saving
├── assets/                   # Images, Fonts, Icons
├── package.json              # Dependencies & Scripts
└── README.md
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Node.js (v18 or later)
- `pnpm` (recommended) or `npm`
- Expo Go app on your phone (for development)

### Steps

```bash
# 1. Install dependencies
pnpm install

# 2. Start the development server
pnpm start

# 3. Run on your device
# Scan the QR code with the Expo Go app (Android) or Camera app (iOS)
```

### Build for Production (Android APK)

```bash
# To build a local APK for testing:
npx expo run:android --variant release
```

---

## 🖼️ Image Branding Pipeline

The branding is handled by the `BrandingCanvas` component and exported using `ViewShot`:

1. **Capture:** `expo-camera` captures the raw product photo.
2. **Layering:** `BrandingCanvas` overlays the raw photo with gradients, text, and labels.
3. **Rendering:** `ViewShot` captures the rendered `BrandingCanvas` as a high-resolution JPG.
4. **Saving:** `StorageService` uses `MediaLibrary` to save the file to a dedicated `ShilpaKala` album.

---

## 🙏 Acknowledgements

- Artisan communities of **Channapatna** and **Kinnala**, Karnataka
- Built for self-employment and digital literacy among Indian artisans.
- Inspired by India's rich tradition of *Shilpa Shastra* — the ancient science of craft

---

<div align="center">

**Shilpa-Kala** — *Giving ancient craft a modern voice.*

🪵 Made with ❤️ for the artisans of Karnataka

</div>

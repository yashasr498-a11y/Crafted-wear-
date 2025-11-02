# Crafted Wear - Premium Streetwear Landing Page

A modern, luxury streetwear brand landing page built with Next.js, featuring dark noir aesthetics, glassmorphism effects, and smooth animations.

## Features

- 🎨 **Dark Luxury Design** - Black & gold color palette with marble textures
- ✨ **Glassmorphism Effects** - Modern glass-like UI components
- 🎭 **3D Transforms** - Interactive 3D card effects on hover
- 🌟 **Smooth Animations** - Framer Motion powered transitions
- 📱 **Fully Responsive** - Optimized for all device sizes
- ⚡ **Next.js 15** - Latest features and optimizations
- 🎯 **TypeScript** - Type-safe development

## Design Philosophy

Crafted Wear combines the elegance of luxury brands like Gucci with the clean, modern aesthetic of Apple. The result is a premium streetwear experience featuring:

- Dark noir backgrounds with spotlight effects
- Reflective marble textures
- Holographic logo reflections
- 3D-inspired product mockups
- Gold accent colors for premium feel

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Fonts**: Playfair Display (display), Inter (body)
- **Images**: Next.js Image optimization with Unsplash

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Build for Production

```bash
npm run build
npm start
```

## Project Structure

```
crafted-wear/
├── app/
│   ├── layout.tsx       # Root layout with fonts
│   ├── page.tsx         # Home page
│   └── globals.css      # Global styles & utilities
├── components/
│   ├── Hero.tsx         # Hero section with model
│   ├── Products.tsx     # Product grid with filters
│   ├── About.tsx        # About section
│   └── Footer.tsx       # Footer component
├── public/              # Static assets
└── tailwind.config.ts   # Tailwind configuration
```

## Customization

### Colors
Edit `tailwind.config.ts` to customize the gold and noir color palettes.

### Products
Update the products array in `components/Products.tsx` to add/modify products.

### Images
Replace Unsplash URLs with your own product images in the components.

## License

MIT License - feel free to use this for your own projects!

---

Built with ❤️ for modern streetwear enthusiasts

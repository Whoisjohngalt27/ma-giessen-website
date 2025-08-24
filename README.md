# M&A Gießen Website

Eine professionelle Website für die M&A-Beratung in Gießen, entwickelt mit Astro und Tailwind CSS.

## 🚀 Über das Projekt

Diese Website präsentiert die Dienstleistungen der M&A Gießen Beratung, die sich auf Mergers & Acquisitions für mittelständische Unternehmen in der Region Hessen spezialisiert hat.

## ✨ Features

- **Responsive Design** - Optimiert für alle Geräte
- **Moderne UI/UX** - Mit Tailwind CSS gestaltet
- **Deutsche Lokalisierung** - Vollständig auf Deutsch
- **SEO-optimiert** - Meta-Tags und semantische Struktur
- **Schnelle Performance** - Dank Astro's statischer Generierung

## 📱 Seiten

- **Startseite** - Übersicht und Hero-Sektion
- **Leistungen** - Detaillierte Servicebeschreibungen
- **Standorte** - Informationen über Gießen und regionale Abdeckung
- **Über uns** - Firmengeschichte, Team und Werte
- **Kontakt** - Kontaktformular und Firmeninformationen

## 🛠️ Technologie-Stack

- **Astro** - Moderne Web-Framework für statische Websites
- **Tailwind CSS** - Utility-first CSS Framework
- **TypeScript** - Für bessere Code-Qualität
- **Responsive Design** - Mobile-first Ansatz

## 🚀 Entwicklung starten

### Voraussetzungen

- Node.js (Version 18 oder höher)
- npm oder yarn

### Installation

```bash
# Repository klonen
git clone [repository-url]
cd ma-giessen-website

# Abhängigkeiten installieren
npm install

# Entwicklungsserver starten
npm run dev
```

Die Website ist dann unter `http://localhost:4321` verfügbar.

### Build-Befehle

```bash
# Produktions-Build erstellen
npm run build

# Build-Vorschau starten
npm run preview
```

## 📁 Projektstruktur

```
src/
├── components/          # Wiederverwendbare Komponenten
│   ├── Navigation.astro
│   └── Footer.astro
├── layouts/            # Layout-Templates
│   └── Layout.astro
├── pages/              # Seiten
│   ├── index.astro     # Startseite
│   ├── services.astro  # Leistungen
│   ├── locations.astro # Standorte
│   ├── about.astro     # Über uns
│   └── contact.astro   # Kontakt
└── styles/             # CSS-Dateien
    └── global.css      # Tailwind CSS Import

public/                 # Statische Assets
├── favicon.svg
└── ...
```

## 🎨 Design-System

- **Primärfarbe**: Blau (#2563EB)
- **Sekundärfarben**: Grautöne für Text und Hintergründe
- **Typografie**: Klare, lesbare Schriftarten
- **Spacing**: Konsistente Abstände mit Tailwind's Spacing-System

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🔧 Anpassungen

### Farben ändern

Die Hauptfarben können in den Tailwind-Klassen angepasst werden. Suchen Sie nach `blue-600` und ersetzen Sie es durch Ihre gewünschte Farbe.

### Inhalte bearbeiten

Alle Texte sind in den entsprechenden `.astro`-Dateien enthalten und können direkt bearbeitet werden.

### Neue Seiten hinzufügen

1. Neue `.astro`-Datei in `src/pages/` erstellen
2. Layout und Navigation importieren
3. In der Navigation hinzufügen

## 📈 Performance

- **Lighthouse Score**: Ziel > 90
- **Core Web Vitals**: Optimiert
- **Bundle Size**: Minimiert durch Astro

## 🚀 Deployment

### Vercel (Empfohlen)

```bash
# Vercel CLI installieren
npm i -g vercel

# Projekt deployen
vercel
```

### Andere Plattformen

Der statische Build kann auf jeder Hosting-Plattform deployed werden:
- Netlify
- GitHub Pages
- AWS S3
- etc.

## 📝 Lizenz

Dieses Projekt ist für die M&A Gießen Beratung entwickelt worden.

## 🤝 Support

Bei Fragen oder Problemen wenden Sie sich an das Entwicklungsteam.

---

**Entwickelt mit ❤️ für M&A Gießen**

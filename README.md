# Scroll-Powered Carousel Component

A modern, interactive carousel component that advances through slides based on scroll position. Built with vanilla JavaScript, GSAP animations, and smooth scrolling for an engaging user experience.

## 🚀 Features

- **Scroll-Triggered Navigation**: Carousel advances through slides based on scroll position
- **Smooth Animations**: GSAP-powered transitions with clip-path reveals and parallax effects
- **Dynamic Content**: 5 slides showcasing different project types (websites, branding, experiences)
- **Progress Indicators**: Visual progress bars showing current slide position
- **Responsive Design**: Mobile-optimized with responsive breakpoints
- **Smooth Scrolling**: Lenis integration for buttery-smooth scroll experience
- **Marquee Text Effects**: Animated text that continuously scrolls horizontally

## 🛠️ Technologies Used

- **JavaScript (ES6+)**: Vanilla JS with modern features
- **GSAP**: Professional animation library for smooth transitions
- **Lenis**: Smooth scrolling library
- **Vite**: Fast build tool and development server
- **CSS3**: Modern styling with responsive design
- **HTML5**: Semantic markup structure

## 📁 Project Structure

```
component-25/
├── index.html              # Main HTML file
├── script.js               # Main JavaScript logic
├── slides.js               # Slide data configuration
├── styles.css              # CSS styles
├── vite.config.js          # Vite configuration
├── package.json            # Dependencies and scripts
├── package-lock.json       # Locked dependency versions
├── public/                 # Static assets
│   ├── slide-img-1.jpg     # Slide images
│   ├── slide-img-2.jpg
│   ├── slide-img-3.jpg
│   ├── slide-img-4.jpg
│   └── slide-img-5.jpg
└── README.md               # This file
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** (version 16 or higher)
- **npm** (comes with Node.js)

### Installation

1. **Clone or download the project**
   ```bash
   # If cloning from a repository
   git clone <repository-url>
   cd component-25
   
   # Or navigate to the project directory if already downloaded
   cd component-25
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   - Navigate to `http://localhost:5173` (or the URL shown in terminal)
   - The application should now be running locally

## 🎯 How It Works

### Core Functionality

1. **Scroll Detection**: Uses GSAP ScrollTrigger to detect scroll position within the carousel section
2. **Slide Management**: Dynamically creates and removes slides based on scroll direction
3. **Animation System**: 
   - Forward scroll: Slides animate from bottom to top
   - Backward scroll: Slides animate from top to bottom
   - Clip-path animations create smooth reveal effects
4. **Progress Tracking**: Visual progress bars update based on scroll position

### Key Components

- **Navigation**: Fixed header with "nova" branding and menu items
- **Intro Section**: Opening statement section
- **Carousel Section**: Main interactive area with pinned scrolling
- **Outro Section**: Closing statement section
- **Progress Bars**: Visual indicators at the bottom of carousel

## 🎨 Customization

### Adding/Modifying Slides

Edit `slides.js` to modify slide content:

```javascript
const slides = [
  {
    tag: "Website",                    // Slide category tag
    marquee: "Project Title",          // Marquee text
    image: "/slide-img-1.jpg"          // Image path
  },
  // Add more slides...
];
```

### Styling Changes

- **Colors**: Modify CSS variables in `styles.css`
- **Typography**: Change font families and sizes
- **Animations**: Adjust GSAP animation parameters in `script.js`
- **Layout**: Modify responsive breakpoints and spacing

### Image Requirements

- **Format**: JPG, PNG, or WebP
- **Aspect Ratio**: 16:9 or similar landscape ratio recommended
- **Size**: Minimum 1920x1080px for optimal quality
- **Naming**: Follow pattern `slide-img-1.jpg`, `slide-img-2.jpg`, etc.

## 🚀 Deployment

### Build for Production

1. **Create production build**
   ```bash
   npm run build
   ```

2. **Build output**
   - Creates a `dist/` folder with optimized files
   - All assets are minified and optimized
   - Ready for deployment to any static hosting service

### Deployment Options

#### Option 1: Netlify (Recommended)

1. **Connect your repository** to Netlify
2. **Build settings**:
   - Build command: `npm run build`
   - Publish directory: `dist`
3. **Deploy automatically** on git push

#### Option 2: Vercel

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

#### Option 3: GitHub Pages

1. **Add to package.json**
   ```json
   {
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

2. **Install gh-pages**
   ```bash
   npm install --save-dev gh-pages
   ```

3. **Deploy**
   ```bash
   npm run deploy
   ```

#### Option 4: Traditional Web Server

1. **Upload files** from `dist/` folder to your web server
2. **Configure server** to serve static files
3. **Ensure proper MIME types** for JavaScript and CSS files

### Server Requirements

- **Static file hosting** capability
- **HTTPS** recommended for production
- **Gzip compression** for better performance
- **Cache headers** for static assets

## 🔧 Configuration

### Vite Configuration (`vite.config.js`)

```javascript
export default defineConfig({
  build: {
    assetsInclude: ["**/*.jpeg", "**/*.jpg", "**/*.png", "**/*.svg", "**/*.gif"],
    copyPublicDir: true,
    rollupOptions: {
      output: {
        assetFileNames: "assets/[name].[ext]",
      },
    },
  },
});
```

### Environment Variables

Create a `.env` file for environment-specific settings:

```env
# Development
VITE_DEV_MODE=true

# Production
VITE_API_URL=https://your-api.com
```

## 🐛 Troubleshooting

### Common Issues

1. **Images not loading**
   - Ensure images are in the `public/` folder
   - Check file paths in `slides.js`
   - Verify image file names match exactly

2. **Animations not working**
   - Check browser console for GSAP errors
   - Ensure all dependencies are installed
   - Verify ScrollTrigger plugin is registered

3. **Scroll not working**
   - Check if Lenis is properly initialized
   - Verify ScrollTrigger configuration
   - Ensure carousel section exists in DOM

4. **Build errors**
   - Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility
   - Verify all dependencies are up to date

### Performance Optimization

- **Image optimization**: Compress images before adding to `public/`
- **Code splitting**: Consider lazy loading for large components
- **Caching**: Implement proper cache headers for static assets
- **CDN**: Use CDN for faster global delivery

## 📱 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## 🙏 Acknowledgments

- **GSAP** for powerful animation capabilities
- **Lenis** for smooth scrolling experience
- **Vite** for fast development and building
- **Inter font** for beautiful typography

---

**Note**: This component is designed to be integrated into larger applications. Ensure proper testing across different devices and browsers before production deployment.

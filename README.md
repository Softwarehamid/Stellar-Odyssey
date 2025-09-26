# 🌌 Stellar Odyssey

A stunning, interactive 3D solar system simulation built with Three.js featuring realistic planetary motion, beautiful visual effects, and immersive exploration.

![Stellar Odyssey](https://img.shields.io/badge/Status-Active-brightgreen)
![Three.js](https://img.shields.io/badge/Three.js-r128-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Features

### 🪐 **Realistic Solar System**

- **8 Planets** with accurate orbital mechanics and elliptical orbits
- **Real astronomical data** including orbital periods, distances, and inclinations
- **Dynamic planetary rotation** with realistic spin rates
- **Saturn's iconic rings** with procedural textures
- **Planetary atmospheres** for applicable worlds

### 🎮 **Interactive Controls**

- **Orbit Controls** - Drag to rotate, scroll to zoom, smooth navigation
- **Planet Focus** - Click any planet to fly to it and view detailed information
- **Keyboard Shortcuts**:
  - `Space` - Play/Pause orbital motion
  - `L` - Toggle planet labels
  - `H` - Toggle info panel
  - `R` / `Escape` - Reset camera to home position

### 🌟 **Advanced Visual Effects**

- **Bloom Post-Processing** - Radiant sun glow and atmospheric effects
- **Logarithmic Depth Buffer** - Eliminates z-fighting across vast distances
- **Distance-Based Fading** - Orbit rings fade intelligently with camera distance
- **Enhanced Sun Glow** - Procedural sprite-based solar radiance
- **Atmospheric Lighting** - Dynamic point lighting from the sun

### 📱 **User Experience**

- **Responsive Design** - Works on desktop and mobile devices
- **Loading Screen** - Smooth startup with progress indication
- **Info Panels** - Detailed planetary data with beautiful thumbnails
- **Speed Control** - Adjust time scale from 0.1x to 5x speed
- **Auto-Rotation** - Optional automatic camera rotation

## 🚀 Getting Started

### Prerequisites

- Modern web browser with WebGL support
- No installation required - runs directly in browser!

### Running Locally

1. Clone the repository:

```bash
git clone https://github.com/Softwarehamid/Stellar-Odyssey.git
cd Stellar-Odyssey
```

2. Open `index.html` in your web browser, or serve with a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve

# PHP
php -S localhost:8000
```

3. Navigate to `http://localhost:8000` and explore the cosmos! 🌌

## 🎯 Controls Guide

| Input            | Action                               |
| ---------------- | ------------------------------------ |
| **Mouse Drag**   | Rotate camera around solar system    |
| **Mouse Wheel**  | Zoom in/out (30-1000 units)          |
| **Click Planet** | Focus camera and show planet details |
| **Spacebar**     | Play/Pause orbital motion            |
| **L Key**        | Toggle planet labels on/off          |
| **H Key**        | Toggle info panel visibility         |
| **R/Escape**     | Reset camera to home position        |

## 🛠️ Technical Highlights

### Performance Optimizations

- **Logarithmic Depth Buffer** - Precise depth rendering across solar system scales
- **Efficient Bloom Pipeline** - Custom EffectComposer with proper screen rendering
- **Capped Pixel Ratio** - Optimized for high-DPI displays (max 1.75x)
- **Distance Culling** - Smart fading of distant orbital elements

### Rendering Features

- **Custom Post-Processing** - EffectComposer with UnrealBloomPass
- **Depth-Aware Orbit Rings** - No depth conflicts with depthWrite: false
- **Procedural Textures** - Generated planet thumbnails and solar glow
- **Additive Blending** - Realistic light accumulation effects

### Astronomical Accuracy

- **Kepler's Laws** - Elliptical orbits with proper eccentricity
- **Real Data** - Authentic orbital periods, inclinations, and distances
- **Scaled System** - Proportionally accurate while maintaining visibility
- **Dynamic Time** - Adjustable simulation speed with realistic motion

## 📊 Planet Data

| Planet  | Radius | Distance (AU) | Period (Days) | Inclination |
| ------- | ------ | ------------- | ------------- | ----------- |
| Mercury | 2.5    | 58            | 88            | 7.0°        |
| Venus   | 3.8    | 108           | 225           | 3.4°        |
| Earth   | 4.0    | 150           | 365           | 0.0°        |
| Mars    | 2.8    | 228           | 687           | 1.9°        |
| Jupiter | 15.0   | 370           | 4333          | 1.3°        |
| Saturn  | 7.5    | 230           | 10747         | 2.5°        |
| Uranus  | 6.0    | 480           | 30589         | 0.8°        |
| Neptune | 5.8    | 600           | 59800         | 1.8°        |

## 🎨 Customization

The simulation is highly customizable:

- **Planet Properties** - Modify colors, sizes, and orbital parameters
- **Visual Effects** - Adjust bloom strength, glow intensity, and fading
- **UI Elements** - Customize panel styles and control layouts
- **Camera Behavior** - Set custom limits and animation curves

## 🤝 Contributing

Contributions are welcome! Areas for improvement:

- Additional celestial bodies (moons, asteroids, comets)
- More detailed planetary textures
- Enhanced particle effects
- VR/AR support
- Mobile gesture controls

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌟 Acknowledgments

- **Three.js** - Incredible 3D graphics library
- **NASA** - Astronomical data and inspiration
- **WebGL Community** - Techniques and optimizations
- **Open Source** - Standing on the shoulders of giants

## 🔗 Links

- **Live Demo**: [Stellar Odyssey](https://softwarehamid.github.io/Stellar-Odyssey/)
- **Repository**: [GitHub](https://github.com/Softwarehamid/Stellar-Odyssey)
- **Issues**: [Report Bugs](https://github.com/Softwarehamid/Stellar-Odyssey/issues)

---

_"The cosmos is within us. We are made of star-stuff."_ - Carl Sagan 🌌

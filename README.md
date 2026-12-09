# DORMER — Smart Home Automation Dashboard

**A premium, interactive smart-living dashboard concept by IAPFSAI Technologies Private Limited.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/dormer-smart-home-dashboard/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## Project overview

DORMER is a responsive front-end dashboard concept that presents a unified interface for monitoring and interacting with smart-home environments. It brings room navigation, scene presets, device controls, climate settings, energy summaries and a security section into a cohesive user experience.

The interface is designed around a premium residential experience: a room-oriented overview, an isometric home visualization, clear status indicators and accessible controls across desktop, tablet and mobile screen sizes.

This repository contains a browser-runnable front-end implementation reconstructed from a short visual reference recording. It is intended to demonstrate interface design and interaction patterns for a smart-home experience.

## Experience and capabilities

### Home overview
- Isometric SVG floor-plan visualization with selectable room hotspots.
- Room-focused dashboard layout for navigating the home.
- At-a-glance summaries for climate and energy.

### Smart scenes
- Scene presets for Away, Morning, Relax, Movie and Night.
- Active scene feedback and updates to the relevant lighting controls.

### Room and device interactions
- Interactive sidebar navigation for Overview, Rooms, Climate, Energy and Security.
- Room device switches with visual state feedback.
- Device search by name.

### Climate controls
- Target temperature adjustment using increment and decrement controls.
- Thermostat visualization with dynamic fill feedback.
- Room-level temperature summaries.

### Energy and presentation
- Energy overview with an inline SVG chart.
- Light and dark appearance modes.
- Responsive layouts for desktop, tablet and mobile.
- Keyboard-operable room selection, accessible buttons and reduced-motion styling.

> **Implementation note:** The repository currently provides front-end interactions and illustrative dashboard data. It does not establish a connection to physical smart-home devices, sensors, cameras, HVAC systems, energy meters or a production home-automation backend. Device states and dashboard readings should therefore be treated as demo interactions, not live telemetry.

## Technology

| Technology | Purpose |
|---|---|
| HTML5 | Dashboard structure and semantic interface |
| CSS3 | Layout, responsive styling, themes and motion preferences |
| Vanilla JavaScript | Client-side interactions and UI state |
| Inline SVG | Isometric floor plan and energy visualization |
| Python HTTP server | Optional local static-file serving |

The implementation is intentionally lightweight. No package installation, framework runtime or build pipeline is required to run the current static version.

## Run locally

### Prerequisites
- A modern web browser.
- Python 3, only if using the local HTTP server option.

### Start the project

Clone the repository:

```bash
git clone https://github.com/mrchandrayee/dormer-smart-home-dashboard.git
cd dormer-smart-home-dashboard
```

Start a local static server:

```bash
python -m http.server 8000
```

Open the following address in your browser:

```text
http://localhost:8000
```

You can also open `index.html` directly in a browser. Using a local server is recommended for a more consistent development experience.

## Repository structure

```text
dormer-smart-home-dashboard/
├── index.html    # Dashboard markup and page structure
├── style.css     # Visual system, responsive layout and themes
├── script.js     # Client-side interactions
└── README.md     # Project documentation
```

## Usage

1. Open the dashboard and explore the Overview.
2. Select a room from the floor-plan hotspots or Rooms navigation.
3. Try the scene presets and observe the interface state changes.
4. Use the device controls to explore switch interactions.
5. Open Climate to adjust the target temperature.
6. Review the Energy visualization and switch between light and dark themes.
7. Resize the browser to inspect responsive behavior.

All controls in this version are intended for front-end demonstration. They do not issue commands to real devices.

## Reference and reconstruction scope

The starting visual reference was a 21-second screen recording of a DORMER-branded smart-home dashboard. The recording showed an isometric home overview, scene presets, climate information, kitchen and dining controls, a thermostat-oriented climate screen and a light/dark theme transition.

The recording also contained small development-tool panels with references to TypeScript, Vite, GSAP and `document.startViewTransition`. Those fragments were not sufficiently legible to reproduce the original source project or verify its complete implementation. This repository is therefore a functional front-end reconstruction of the visible experience, not a source-code extraction or a claim of equivalence with the original TypeScript/Vite/GSAP application.

## Current scope and future integration

The current deliverable focuses on the presentation layer and browser-side interactions. A production smart-home deployment would require additional engineering, including device/vendor integrations, authenticated APIs, persistent state, real telemetry, authorization, operational monitoring and security controls. These capabilities are not represented as implemented in this repository.

## Ownership and licensing

The original implementation, custom interface work, project-specific design assets and documentation authored for this repository are presented as the intellectual property of **IAPFSAI Technologies Private Limited**, subject to applicable third-party rights and the repository's published licence.

**Copyright © IAPFSAI Technologies Private Limited. All rights reserved.**

The repository currently includes an MIT `LICENSE` file. Please refer to that file for the licence terms governing use of the distributed repository. Third-party technologies, libraries, assets and services remain the property of their respective owners and are governed by their own licences or terms. Nothing in this README transfers ownership of third-party materials to IAPFSAI Technologies Private Limited.

---

**IAPFSAI Technologies Private Limited**  
Enterprise software, product engineering and digital solutions.

Website: https://iapfsai.com  
Products: https://iapfsai.com/products

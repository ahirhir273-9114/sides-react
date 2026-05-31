# Sides

A React demo showcasing animated sidebar navigation layouts over full-screen video backgrounds. The project includes two sidebar variants—a horse-themed slide-out panel and a Red Dead Redemption 2–inspired icon sidebar—both driven by [Framer Motion](https://www.framer.com/motion/) animations.

## Features

- **Full-screen video backgrounds** with a dark overlay for readable UI
- **Two sidebar implementations** you can swap in `App.js`:
  - **Sidebar** — slides in from the left with text menu items (Signup, Login, Our Team, etc.)
  - **Sidebar2** *(active by default)* — icon bar with animated labels (Home, Wild Life, Weapons, Play Online, Account)
- **Shared top navigation** (`Nav`) with a hamburger toggle and header links
- **Smooth animations** for sidebar open/close, opacity, and hover interactions
- **Responsive layout** using CSS flexbox and absolute positioning

## Tech Stack

| Technology | Purpose |
|---|---|
| [React 19](https://react.dev/) | UI framework |
| [Create React App](https://create-react-app.dev/) | Build tooling and dev server |
| [Framer Motion 12](https://www.framer.com/motion/) | Sidebar slide and fade animations |
| [react-icons](https://react-icons.github.io/react-icons/) | Menu and navigation icons |
| [React Router DOM 7](https://reactrouter.com/) | Listed as a dependency (routing is not wired up yet) |

## Project Structure

```
sides/
├── public/
│   ├── index.html          # HTML shell
│   ├── manifest.json       # PWA manifest
│   └── robots.txt
├── src/
│   ├── App.js              # Root component — renders Sidebar2 by default
│   ├── Nav.js / Nav.css    # Top navigation bar with menu toggle
│   ├── Sidebar.js / Sidebar.css   # Horse-themed slide-out sidebar
│   ├── Sidebar2.js / Sidebar2.css # RDR2-themed icon sidebar (active)
│   ├── horse.mp4           # Background video for Sidebar
│   ├── rdr2.mp4             # Background video for Sidebar2
│   ├── index.js            # React entry point
│   └── index.css           # Global styles
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or later recommended)
- npm (comes with Node.js)

### Installation

```bash
# Clone or navigate to the project directory
cd sides

# Install dependencies
npm install

# react-icons is used in the components but is not listed in package.json — install it manually
npm install react-icons
```

### Development

```bash
npm start
```

Opens the app at [http://localhost:3000](http://localhost:3000). The page reloads automatically when you save changes.

### Production Build

```bash
npm run build
```

Outputs an optimized production bundle to the `build/` folder.

### Tests

```bash
npm test
```

Runs the test runner in interactive watch mode (Create React App + Jest + React Testing Library).

## Usage

### Switching Sidebar Variants

In `src/App.js`, comment or uncomment the sidebar you want to display:

```jsx
function App() {
  return (
    <div className="App">
      {/* <Sidebar/> */}
      <Sidebar2/>
    </div>
  );
}
```

### How the Sidebar Works

1. Click the **hamburger menu** in the top-left (`Nav` component) to toggle the sidebar open.
2. **Sidebar** — the panel slides in from the left (`x: -385` → `x: 0`) over 2 seconds. Click the close icon to dismiss it.
3. **Sidebar2** — the icon bar shifts right and text labels fade in. Click the close icon (top-left of the sidebar area) to collapse it.

Both variants pass a `click` handler and open/closed state (`b`) to `Nav`, which hides the menu icon while the sidebar is open.

## Components

| Component | Description |
|---|---|
| `App` | Root wrapper; mounts the active sidebar variant |
| `Nav` | Fixed top bar with hamburger toggle, nav links (Home, Contact Us, About Us), and a decorative icon |
| `Sidebar` | Left slide-out panel with blurred backdrop, close button, and text-based menu links |
| `Sidebar2` | Vertical icon sidebar with paired text labels, themed around outdoor/gaming navigation |

## Media Assets

Background videos are imported directly in the sidebar components:

- `src/horse.mp4` — used by `Sidebar`
- `src/rdr2.mp4` — used by `Sidebar2`

Videos are set to `autoPlay`, `muted`, and `loop` for seamless background playback.

## Scripts

| Command | Description |
|---|---|
| `npm start` | Start the development server |
| `npm run build` | Create a production build |
| `npm test` | Run tests in watch mode |
| `npm run eject` | Eject from Create React App (one-way, not recommended) |

## Notes

- **react-icons** must be installed separately (see Installation above).
- **React Router** is included in `package.json` but routing is not implemented yet—menu items are static headings.
- The default CRA test in `App.test.js` looks for "learn react" text and will fail against the current UI; update it if you plan to use the test suite.

## License

Private project (`"private": true` in `package.json`).

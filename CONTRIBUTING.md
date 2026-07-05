# Contributing to Nyan-Cororin

Thank you for your interest in contributing to Nyan-Cororin! 🐱🐾

## How to Contribute

### Reporting Bugs
1. Check the [Issues](https://github.com/imshota1009/Nyan-Cororin/issues) page to see if the bug has already been reported.
2. If not, open a new issue.
3. Provide as much detail as possible — browser, OS, steps to reproduce, and screenshots if applicable.

### Suggesting Features
1. Open a new issue to suggest a feature.
2. Describe the feature clearly and explain how it would improve the gameplay experience (e.g., new stages, new playable cats, or accessory options).

### Submitting Code Changes
1. Fork the repository.
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Make your changes and test them locally (since tilt sensors require HTTPS, testing on `localhost` or via `npx serve public` is recommended).
4. Commit with a clear message: `git commit -m "Add: description of change"`
5. Push to your fork: `git push origin feature/your-feature-name`
6. Open a Pull Request against the `main` branch.

## Code Style & Development
- Since the game is contained inside `public/index.html`, keep the code readable and document non-obvious 3D or physics logics (Three.js and Cannon.js).
- When tweaking physics properties (mass, friction, gravity), make sure to test responsiveness on both desktop and mobile devices.

## Questions?
Feel free to open an issue if you need guidance understanding the physics engine or rendering configurations.

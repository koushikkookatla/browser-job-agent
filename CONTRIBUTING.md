# Contributing to Browser‑Job‑Agent

## 👋 Code of Conduct
This project adheres to the **Contributor Covenant** code of conduct. Please review it before participating.

## 🛠️ How to contribute
1. **Fork the repository** and clone it locally.
2. **Create a new branch** for your feature/bugfix (`git checkout -b feature/foo`).
3. **Make your changes** following the project's coding style (see `src/` for style hints).
4. **Run the existing tests** (once they're added) or at least verify that the app starts:
   ```bash
   uvicorn src.backend.app:app --reload
   npm run dev   # in src/frontend
   ```
5. **Commit** your changes with a clear message (`git commit -m "Add foo feature"`).
6. **Push** to your fork (`git push origin feature/foo`).
7. **Open a Pull Request** against the `main` branch of the original repo.

## 📋 Development checklist
- [ ] Code follows the project's style (black for Python, prettier for JS/TS).
- [ ] All new endpoints have at least a basic docstring / JSDoc comment.
- [ ] UI components use Tailwind utilities and respect the iOS‑like colour palette.
- [ ] Offline model path is configurable via `.env`.
- [ ] SQLite schema migrations are documented (or use Alembic if you add them).

## 🐛 Reporting bugs
- Open a new Issue on GitHub, describing the problem, steps to reproduce, and your environment (OS, Python version, Node version, model used).

## 💡 Feature requests
- Feel free to start a discussion or open an Issue with the label `feature request`.

## 📬 Contact
- For any questions, reach out via the GitHub **Discussions** tab or open an Issue.

**Thanks again for helping make Browser‑Job‑Agent better!**

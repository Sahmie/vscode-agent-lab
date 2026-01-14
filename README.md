<div align="center">

# 🎯 Soc Ops

### **Break the ice, make connections, have fun!**

A modern social bingo game designed for in-person mixers, team events, and conferences.  
Find people who match the prompts, mark your squares, and race to get **5 in a row**! 🏆

[🚀 Quick Start](#-quick-start) • [✨ Features](#-features) • [🎓 Workshop](#-vs-code-agent-lab-workshop) • [🤝 Contributing](#-contributing)

---

</div>

## ✨ Features

- 🎲 **Interactive Bingo Board** – Tap squares to mark matches as you meet people
- 🎨 **Beautiful Design** – Modern, responsive UI built with React and Tailwind CSS v4
- 📱 **Mobile-First** – Works perfectly on phones, tablets, and desktops
- ⚡ **Lightning Fast** – Built with Vite for instant hot reload during development
- 🎉 **Celebration Mode** – Animated victory screen when you get BINGO!
- 🔄 **Easy Reset** – Start fresh rounds with one tap
- 🛠️ **Fully Customizable** – Edit questions to match your event theme

## 🎯 How It Works

1. **Start the Game** – Open the app and hit "Start Game"
2. **Mingle & Connect** – Walk around and find people who match each square
3. **Mark Your Board** – Tap squares when you find a match
4. **Get 5 in a Row** – Complete a line horizontally, vertically, or diagonally to win!
5. **Celebrate** – Watch the confetti fly! 🎊

Perfect for:
- 🏢 Team building events
- 🎤 Conference networking
- 🎓 Orientation sessions  
- 🎊 Social gatherings
- 👥 Icebreaker activities

## 🚀 Quick Start

### Prerequisites

- [Node.js 22](https://nodejs.org/) or higher

### Installation & Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

Your game will be running at `http://localhost:5173` 🎮

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` folder, ready to deploy!

## 🚢 Deployment

This project is configured for automatic deployment to **GitHub Pages**.  
Every push to `main` triggers a new deployment – your changes go live automatically! 🌐

## 🎓 VS Code Agent Lab Workshop

This project doubles as a **hands-on workshop** for learning VS Code's AI agent capabilities!

**👉 [Follow the Lab Guide](.lab/GUIDE.md)** to:
- Learn context engineering with AI agents
- Master agentic development workflows
- Build custom agents for specialized tasks
- Explore TDD with AI assistance
- Design beautiful frontends with AI collaboration

The workshop takes ~1 hour and teaches you to harness AI agents for faster, more creative development.

## 🛠️ Tech Stack

- **React 19** – Modern UI library
- **TypeScript** – Type-safe development
- **Tailwind CSS v4** – Utility-first styling with the latest features
- **Vite** – Next-generation frontend tooling
- **Vitest** – Fast unit testing

## 🎨 Customization

Want to customize the questions for your event? Check out:
- `src/data/` – Question data and game configuration
- `.github/agents/quiz-master.agent.md` – AI agent for generating creative prompts

Use the Quiz Master agent to generate themed question sets:
- Tech conferences → coding and developer culture
- Team events → workplace and collaboration  
- Academic → research and learning
- Creative industries → art, design, and innovation

## 🤝 Contributing

Contributions are welcome! Whether it's:
- 🐛 Bug fixes
- ✨ New features
- 📝 Documentation improvements
- 🎨 Design enhancements

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 💬 Support

- 📖 [Documentation](.lab/GUIDE.md)
- 🐛 [Report Issues](../../issues)
- 💡 [Request Features](../../issues/new)
- 👥 [Discussions](../../discussions)

---

<div align="center">

**Built with ❤️ for bringing people together**

Made by [Harald Kirschner](https://github.com/digitarald) and the VS Code team

</div>

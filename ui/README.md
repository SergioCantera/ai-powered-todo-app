# AI-Powered Todo App - Frontend

A modern, AI-enhanced todo application built with Next.js 16, CopilotKit, and shadcn/ui components.

## ✨ Features

- **AI-Powered Assistant**: Integrated AI copilot for natural language todo management
- **Real-time Updates**: Instant UI updates with React state management
- **Beautiful UI**: Modern interface using Tailwind CSS and shadcn/ui
- **Type-Safe**: Built with TypeScript for reliability
- **Responsive Design**: Works seamlessly on all devices
- **LangGraph Integration**: Connected to intelligent backend agent

## 🚀 Tech Stack

- **Framework**: Next.js 16 (App Router)
- **UI Library**: React 19
- **Styling**: Tailwind CSS 4
- **Components**: shadcn/ui (Radix UI)
- **AI Integration**: CopilotKit
- **Type System**: TypeScript 5
- **Icons**: Lucide React
- **Animations**: Framer Motion

## 📋 Prerequisites

- Node.js 18+
- npm or yarn or pnpm
- Python backend running (see `agent-py/README.md`)
- GitHub Personal Access Token

## 🛠️ Installation

1. **Install dependencies:**

   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

2. **Create environment file:**
   Create a `.env.local` file in the `ui` directory:

   ```bash
   # GitHub Models Configuration (OpenAI-compatible)
   OPENAI_API_KEY=your_github_personal_access_token
   OPENAI_BASE_URL=https://models.inference.ai.azure.com
   OPENAI_MODEL=gpt-4o-mini

   # Remote Agent URL (Python FastAPI backend)
   REMOTE_ACTION_URL=http://localhost:8000/copilotkit
   ```

## 🚀 Running the Application

### Development Mode

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

## 📁 Project Structure

```
ui/
├── app/
│   ├── api/
│   │   └── copilotkit/
│   │       └── route.ts       # CopilotKit API route
│   ├── globals.css            # Global styles
│   ├── layout.tsx             # Root layout
│   └── page.tsx               # Home page
├── components/
│   ├── ui/                    # shadcn/ui components
│   ├── AddTodo.tsx            # Add todo dialog
│   ├── Task.tsx               # Individual task component
│   └── TasksList.tsx          # Main tasks list
├── lib/
│   ├── hooks/
│   │   └── use-tasks.tsx      # Tasks state management
│   ├── default-tasks.ts       # Default task data
│   ├── tasks.types.ts         # TypeScript types
│   └── utils.ts               # Utility functions
├── public/                    # Static assets
├── .env.local                 # Environment variables (create this)
├── next.config.ts             # Next.js configuration
├── tailwind.config.ts         # Tailwind configuration
├── tsconfig.json              # TypeScript configuration
└── package.json               # Dependencies
```

## 🎯 Key Components

### CopilotKit Integration

The app uses CopilotKit for AI features:

- **CopilotPopup**: Floating AI assistant interface
- **useCopilotAction**: Exposes actions to the AI (add, update, delete todos)
- **useCopilotReadable**: Makes task data available to the AI

### Task Management

Tasks are managed through:

- **TasksProvider**: React context for state management
- **use-tasks hook**: Custom hook with CopilotKit integration
- **Local Storage**: Persistent storage across sessions

## 🤖 AI Capabilities

The AI assistant can:

- ✅ Add new todos via natural language
- ✅ Mark tasks as complete/incomplete
- ✅ Delete tasks
- ✅ Read and understand your current tasks
- ✅ Provide smart suggestions

### Example AI Commands

Try saying:

- "Add a task to buy groceries"
- "Mark the first task as complete"
- "Delete all completed tasks"
- "What tasks do I have?"

## 🎨 Customization

### Adding New Components

```bash
npx shadcn@latest add [component-name]
```

### Styling

- Modify `app/globals.css` for global styles
- Use Tailwind classes for component styling
- Customize theme in `tailwind.config.ts`

## 🔧 Environment Variables

| Variable            | Description                  | Required |
| ------------------- | ---------------------------- | -------- |
| `OPENAI_API_KEY`    | GitHub Personal Access Token | Yes      |
| `OPENAI_BASE_URL`   | GitHub Models endpoint       | Yes      |
| `OPENAI_MODEL`      | AI model to use              | Yes      |
| `REMOTE_ACTION_URL` | Backend agent URL            | Yes      |

## 🐛 Troubleshooting

### "Network Error" in AI Chat

1. Ensure backend is running on port 8000
2. Check `.env.local` has correct `REMOTE_ACTION_URL`
3. Verify CORS is enabled in backend

### "Unknown error occurred"

1. Restart Next.js dev server
2. Check all environment variables are set
3. Verify GitHub token is valid

### AI Not Responding

1. Check backend logs for errors
2. Ensure `OPENAI_API_KEY` is set correctly
3. Verify network connection to GitHub Models

### Build Errors

```bash
# Clear Next.js cache
rm -rf .next
npm run dev
```

## 🧪 Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## 📦 Key Dependencies

```json
{
  "@copilotkit/react-core": "^1.10.6",
  "@copilotkit/react-ui": "^1.10.6",
  "@copilotkit/runtime": "^1.10.6",
  "next": "16.0.1",
  "react": "19.2.0",
  "tailwindcss": "^4"
}
```

## 🌐 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Import project in Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Other Platforms

Ensure you set all environment variables and the backend URL points to your deployed Python service.

## 🔒 Security Best Practices

- ✅ Never commit `.env.local` to version control
- ✅ Use environment variables for sensitive data
- ✅ Rotate GitHub tokens regularly
- ✅ Validate user input before processing
- ✅ Use HTTPS in production

## 📚 Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [CopilotKit Documentation](https://docs.copilotkit.ai)
- [shadcn/ui Components](https://ui.shadcn.com)
- [Tailwind CSS](https://tailwindcss.com/docs)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

MIT

## 🙏 Acknowledgments

- [CopilotKit](https://www.copilotkit.ai/) - AI integration
- [shadcn](https://ui.shadcn.com/) - UI components
- [Vercel](https://vercel.com/) - Next.js framework
- [GitHub](https://github.com/) - AI models

# Career-reboot-AI
**CareerReboot AI 🚀**

Empowering women to restart their careers with AI-driven guidance, skill development, and community support.

careerReboot AI is a comprehensive career comeback platform designed specifically for women returning to work after career breaks. 
It combines personalized skill gap analysis, AI-driven career insights, interactive learning resources, and community networking 
to help women confidently re-enter the workforce.

**🎯 Problem We Solve**

Women returning to work face unique challenges:
- **Skill Gaps:** Industry has evolved; their skills may be outdated.
- **Confidence Issues:** Imposter syndrome and self-doubt after time away.
- **Lack of Guidance:** No personalized roadmap for their specific situation
- **Limited Mentorship:** Few resources specifically for career returners.
- **Isolation:** No community of people with similar experiences.

**✨ Key Features**


- **AI Career Insights-** Skill gap analysis, readiness scoring, and personalized recommendations
- **Personalized Learning Roadmap -** 3-month customized learning plan with progress tracking
- **Career Path Recommendations -** Multiple paths with match scores and skill breakdowns
- **Learning Resources Hub -** Curated resources, workshops, and skill-based filtering
- **Mentor Messaging -** Direct messaging with experienced mentors and AI guidance
- **Advanced Search -** Multi-category search across jobs, resources, and mentors
- **Progress Tracking -** Visual indicators, milestones, and task completion
- **Export Features -** Download roadmaps and career analysis as PDF
- **Community Network -** Connect with other career returners and share experiences
- **Guest Mode -** Explore all features without signup

**🛠️ Tech Stack**

- **Frontend:** React 18 + TypeScript
- **Styling:** Tailwind CSS + shadcn/ui
- **Build Tool:** Vite
- **State Management:** React Query
- **Animations:** Framer Motion
- **Routing:** React Router
- **Testing:** Vitest + Playwright
- **Linting:** ESLint

**📋 Prerequisites**

- Node.js 16+ or Bun
- npm or yarn package manager

**🚀 Getting Started**

**Installation**
## 🚀 Setup Instructions

```bash
# Clone the repository
git clone https://github.com/yourusername/careerReboot-ai.git
cd career-comeback-ai-main

# Install dependencies
npm install
# or
bun install
```
**Development**

```bash
# Start development server
npm run dev
# or
bun run dev
```
The app will be available at `http://localhost:8080`

**Build**

```bash
# Build for production
npm run build
# or
bun run build
```

**Linting**

```bash
# Check code quality
npm run lint
# or
bun run lint
```

**📖 Usage**

**Guest Mode**

- Visit the home page
- Click "Try Demo" to explore with a demo profile
- Access all features without creating an account

**Sign Up**

- Click "Sign Up" in the navbar
- Enter email, name, and password
- Complete your profile with career information
- Start your personalized journey

**Create Your Learning Plan**

- Go to "Career Analysis" dashboard
- View recommended career paths
- Click "Explore Path" on your desired role
- Complete your 3-month learning roadmap
- Track progress as you complete tasks

**Connect with Mentors**

- Navigate to "Messages"
- Click "New Message"
- Select a mentor from the list
- Start your conversation
- Receive AI-powered guidance

**Export Your Progress**

- On Dashboard or Learning Roadmap
- Click "Export" button
- Choose format (PDF, JSON, CSV)
- Download your report

**🔐 Demo Credentials**

```bash
Email: demo@example.com
Password: Demo123456
```

**📁 Project Structure**

```bash
src/
├── components/          # Reusable UI components
│   ├── ui/             # shadcn/ui components
│   ├── Navbar.tsx      # Navigation bar
│   ├── ChatWindow.tsx  # Messaging interface
│   └── ...
├── pages/              # Page components
│   ├── Dashboard.tsx   # Main dashboard
│   ├── Messaging.tsx   # Messaging page
│   ├── Search.tsx      # Search page
│   └── ...
├── lib/                # Utilities and helpers
│   ├── auth.ts         # Authentication
│   ├── messaging.ts    # Messaging system
│   ├── export.ts       # Export functionality
│   ├── progress.ts     # Progress tracking
│   └── ...
├── App.tsx             # Main app component
└── main.tsx            # Entry point
```

**🔄 Data Persistence**

All user data is stored in browser localStorage:

- User profiles
- Learning progress
- Saved resources
- Conversations
- Export history

**🌐 Browser Support**

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

**📝 Documentation**

- [AppWorkflow](https://AppWorkflow.com) - Complete user journey
- [AI Features](https://AIFeatures.com) - AI implementation details
- [Guest Mode Guide](https://GuideModeGuide.com) - Guest mode features

# Getting Started with CARE Collective v5

Welcome to the CARE Collective v5 development environment! This guide will help you get up and running quickly.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ installed
- npm 8+ or yarn
- Git
- VS Code (recommended)

### Installation
```bash
# Clone the repository
git clone [repository-url]
cd care-collective-v5

# Install dependencies
npm install

# Copy environment configuration
cp .env.example .env.local

# Start development server
npm run dev
```

Visit `http://localhost:3000` to see the application.

## 📁 Project Structure

```
care-collective-v5/
├── 📋 Planning & Strategy
│   ├── V5_REFACTORING_PLAN.md      # Master strategy
│   ├── V5_IMPLEMENTATION_ROADMAP.md # 8-week timeline
│   ├── V5_DESIGN_SYSTEM.md         # Design specifications
│   ├── V5_CLIENT_DECISION_GUIDE.md # Approval workflows
│   ├── V5_INFORMATION_REQUIREMENTS.md # Content needs
│   └── V5_TESTING_STRATEGY.md      # Testing approach
│
├── 🎨 Client Approval System
│   └── client-approvals/
│       ├── dashboard.html          # Project dashboard
│       ├── themes/                 # Theme selection
│       ├── layouts/                # Layout comparison
│       └── components/             # Component gallery
│
├── 📚 Documentation
│   ├── docs/
│   │   ├── planning/              # Project planning docs
│   │   ├── design/                # Design specifications
│   │   └── implementation/        # Implementation guides
│
├── 💻 Source Code (to be implemented)
│   ├── src/
│   │   ├── components/            # React components
│   │   ├── pages/                # Next.js pages
│   │   ├── styles/               # Styling & design tokens
│   │   └── lib/                  # Utilities
│
└── 🧪 Testing
    └── tests/                     # Test suites
```

## 🎯 Current Status

### ✅ **Phase 1 Complete: Foundation & Planning**
- All planning documents created
- Client approval system built
- Interactive decision tools ready
- Project roadmap finalized

### ⏳ **Phase 2 Ready: Brand & Design System**
- Trauma-informed design tokens ready
- Cool Blues & Mint color palette specified
- Component specifications documented
- Client approval tools prepared

## 🛠️ Development Commands

### Core Development
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run type-check   # TypeScript type checking
```

### Testing
```bash
npm run test         # Run unit tests
npm run test:watch   # Run tests in watch mode
npm run test:e2e     # End-to-end tests
npm run test:a11y    # Accessibility testing
npm run test:all     # Run all tests
```

### Development Tools
```bash
npm run storybook    # Component documentation
npm run analyze      # Bundle analysis
npm run clean        # Clean build artifacts
```

## 🎨 Design System Access

### Interactive Client Tools
1. **[Project Dashboard](./client-approvals/dashboard.html)** - Overview and progress
2. **[Theme Selection](./client-approvals/themes/index.html)** - Color palette approval
3. **[Layout Comparison](./client-approvals/layouts/index.html)** - Page layout review
4. **[Component Gallery](./client-approvals/components/index.html)** - UI component testing

### Design References
- **Design System Spec**: [V5_DESIGN_SYSTEM.md](./V5_DESIGN_SYSTEM.md)
- **Color Palette**: Cool Blues & Mint (trauma-informed)
- **Typography**: Inter font family for accessibility
- **Spacing**: 4px base unit system

## 🔧 Configuration

### Environment Variables
Copy `.env.example` to `.env.local` and configure:

```bash
# Database
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Crisis Support (important!)
NEXT_PUBLIC_CRISIS_HOTLINE_NUMBER="988"
NEXT_PUBLIC_ENABLE_CRISIS_SUPPORT=true
NEXT_PUBLIC_ENABLE_QUICK_ESCAPE=true
```

### VS Code Setup
Install recommended extensions:
- ES7+ React/Redux/React-Native snippets
- Tailwind CSS IntelliSense
- ESLint
- Prettier
- TypeScript Importer
- Auto Rename Tag

## ♿ Accessibility Focus

This project prioritizes accessibility and trauma-informed design:

### Testing Requirements
- **WCAG 2.1 AA+** compliance mandatory
- Screen reader testing with NVDA, JAWS, VoiceOver
- Keyboard navigation validation
- Color contrast verification (4.5:1 minimum)
- Touch target validation (44px minimum)

### Trauma-Informed Features
- **Emergency Help Button**: Always visible, <2s response
- **Quick Escape**: ESC key or button to exit safely
- **Calming Colors**: Cool blues and mint palette
- **Gentle Animations**: Reduced motion support

## 🏥 Crisis Support Features

### Emergency Components
- **Emergency Help Button**: Always accessible
- **Crisis Resource Overlay**: Immediate help resources
- **Quick Escape Button**: Safety exit functionality
- **Safety Planning Interface**: Personal safety tools

### Testing Crisis Features
```bash
# Test crisis button response time
npm run test:a11y -- --crisis-mode

# Validate emergency accessibility
npm run test:e2e -- --grep "crisis"
```

## 📱 Mobile-First Development

### Responsive Breakpoints
```css
/* Mobile first approach */
.component {
  /* Mobile styles (default) */
}

@media (min-width: 640px) {
  /* Tablet styles */
}

@media (min-width: 1024px) {
  /* Desktop styles */
}
```

### Touch Target Requirements
- Minimum 44px × 44px for all interactive elements
- Comfortable spacing between touch targets
- Gesture support for common actions

## 🔍 Quality Standards

### Code Quality
- **TypeScript Strict Mode**: Required
- **ESLint + Prettier**: Automated formatting
- **85%+ Test Coverage**: Unit and integration tests
- **100% Accessibility**: WCAG 2.1 AA compliance

### Performance Targets
- **<3s Load Time**: On 3G networks
- **90+ Lighthouse Score**: Performance, accessibility, SEO
- **<200KB Initial Bundle**: Optimized for speed
- **Core Web Vitals**: Green scores required

## 🚦 Development Workflow

### Branch Strategy
```bash
# Feature development
git checkout -b feature/component-name
git commit -m "feat: add accessible button component"
git push origin feature/component-name

# Create pull request for review
```

### Commit Conventions
```bash
feat: new feature
fix: bug fix
docs: documentation changes
style: formatting changes
refactor: code refactoring
test: adding tests
chore: maintenance tasks
```

## 📞 Support & Resources

### Getting Help
- **Documentation**: Check planning documents first
- **Issues**: Create GitHub issue with template
- **Emergency**: Contact project lead immediately

### Useful Links
- **Project Planning**: [V5_REFACTORING_PLAN.md](./V5_REFACTORING_PLAN.md)
- **Implementation Timeline**: [V5_IMPLEMENTATION_ROADMAP.md](./V5_IMPLEMENTATION_ROADMAP.md)
- **Design System**: [V5_DESIGN_SYSTEM.md](./V5_DESIGN_SYSTEM.md)
- **Testing Guide**: [V5_TESTING_STRATEGY.md](./V5_TESTING_STRATEGY.md)

### Team Communication
- **Daily Standups**: 9:00 AM
- **Weekly Reviews**: Friday 3:00 PM
- **Client Demos**: As scheduled
- **Emergency Contact**: [To be provided]

## 🎯 Next Steps

### For New Developers
1. Read all planning documents (30 minutes)
2. Set up development environment
3. Review design system specifications
4. Run test suite to verify setup
5. Try client approval tools
6. Join next team standup

### For Clients
1. Access **[Client Dashboard](./client-approvals/dashboard.html)**
2. Review **[Theme Options](./client-approvals/themes/index.html)**
3. Complete information requirements
4. Schedule approval sessions
5. Provide feedback through approval tools

---

## 🚀 Ready to Build!

You're now ready to contribute to CARE Collective v5! This project will create a safer, more accessible platform for vulnerable communities through trauma-informed design and accessibility excellence.

**Remember**: Every design decision should prioritize user safety, accessibility, and emotional well-being.

---

*Last updated: January 2025*  
*For questions: Contact project team*
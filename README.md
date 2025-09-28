# Khidmy - Help. Learn. Earn.

🚀 **A comprehensive cross-platform marketplace connecting teens with local opportunities in Kuwait**

## 🌟 Overview

Khidmy is a full-stack application that enables teens (13-17) to find jobs and offer services while providing parents with a safe platform to hire trusted young people. Built with modern technologies and designed for scale.

## 📱 Features

### **Core Features**
- 🔐 **Firebase Authentication** - Email/password with phone OTP
- 👥 **Dual User Types** - Teens and Parents with role-based access
- 💼 **Job Marketplace** - Post jobs, browse opportunities, apply
- 🛠️ **Service Listings** - Teens can offer their skills
- 📍 **Location-Based** - GPS integration for local opportunities
- 💬 **Real-time Chat** - Firestore-powered messaging
- ⭐ **Reviews & Ratings** - Build trust through feedback
- 🎮 **Gamification** - XP system, badges, achievements
- 📱 **Push Notifications** - Stay updated with Expo Notifications
- 💳 **Payments** - Tap Payments API integration (Kuwait)
- 🔒 **Safety Features** - Parent consent, ID verification
- 📊 **Admin Dashboard** - Complete management interface

### **Categories**
- 📚 **Tutoring** - Academic help and teaching
- 🧹 **Chores** - Household tasks and maintenance
- 🎨 **Creative** - Design, art, and creative projects
- ⚽ **Sports** - Coaching and sports activities

## 🏗️ Architecture

### **Monorepo Structure**
```
khidmy/
├── apps/
│   ├── mobile/          # React Native (Expo) app
│   ├── admin/           # Next.js admin dashboard
└── packages/
    └── shared/          # Shared types, utilities, Firebase config
```

### **Tech Stack**

#### **Frontend**
- **Mobile**: React Native + Expo Router + NativeWind
- **Admin**: Next.js 15 + Tailwind CSS + shadcn/ui
- **State**: React Context + Firebase Realtime

#### **Backend**
- **Database**: Firebase Firestore
- **Authentication**: Firebase Auth
- **Storage**: Firebase Storage
- **Functions**: Firebase Cloud Functions
- **Notifications**: Firebase Cloud Messaging + Expo

#### **Services**
- **Maps**: Google Maps SDK
- **Payments**: Tap Payments API (Kuwait)
- **Validation**: Zod schemas
- **Deployment**: Vercel (admin) + Expo (mobile)

## 🚀 Quick Start

### **Prerequisites**
- Node.js 18+
- npm 8+
- Expo CLI
- Firebase project
- Google Maps API key
- Tap Payments account

### **Installation**

1. **Clone the repository**
```bash
git clone https://github.com/your-org/khidmy.git
cd khidmy
```

2. **Install dependencies**
```bash
npm run install:all
```

3. **Configure Firebase**
```bash
# Add your Firebase config to:
# packages/shared/src/firebase/config.ts
```

4. **Set up environment variables**
```bash
# Create .env files in apps/mobile and apps/admin
# See .env.example files for required variables
```

5. **Start development**
```bash
# Mobile app
npm run dev:mobile

# Admin dashboard
npm run dev:admin
```

## 📱 Mobile App

### **Key Screens**
- **Welcome** - Onboarding and role selection
- **Authentication** - Signup/login with validation
- **Home** - Dashboard with stats and quick actions
- **Jobs** - Browse and filter job listings
- **Post Job** - Create new job opportunities
- **Chat** - Real-time messaging
- **Profile** - User settings and achievements
- **Map** - Location-based job discovery

### **Features**
- 📍 **GPS Location** - Auto-detect user location
- 🔄 **Real-time Updates** - Live job and message updates
- 📱 **Push Notifications** - Job alerts and messages
- 🎨 **Modern UI** - Khidmy brand colors and design
- 🔒 **Secure** - Parent consent for minors

## 🖥️ Admin Dashboard

### **Management Features**
- 👥 **User Management** - Verify users, view profiles
- 💼 **Job Management** - Monitor job postings and status
- 📊 **Analytics** - Platform statistics and trends
- 🚨 **Moderation** - Handle reports and violations
- 💰 **Payments** - Transaction monitoring
- ⚙️ **Settings** - Platform configuration

### **Real-time Data**
- Live user activity feed
- Job posting monitoring
- Payment tracking
- User verification queue

## 🔧 Development

### **Available Scripts**
```bash
# Development
npm run dev:mobile      # Start mobile app
npm run dev:admin       # Start admin dashboard

# Building
npm run build           # Build all apps
npm run build:mobile    # Build mobile app
npm run build:admin     # Build admin dashboard

# Utilities
npm run lint            # Lint all packages
npm run clean           # Clean node_modules
```

### **Project Structure**
```
apps/mobile/src/
├── components/         # Reusable UI components
├── contexts/          # React contexts (Auth, etc.)
├── navigation/        # App navigation setup
├── screens/           # Screen components
├── services/          # API services
└── lib/              # Utilities and config

apps/admin/src/
├── app/              # Next.js app directory
├── components/       # React components
└── lib/             # Utilities

packages/shared/src/
├── firebase/         # Firebase configuration
├── types/           # TypeScript types
├── validation/      # Zod schemas
└── utils/          # Shared utilities
```

## 🚀 Deployment

### **Vercel Deployment**

1. **Connect to Vercel**
```bash
vercel --prod
```

2. **Set Environment Variables**
```bash
# In Vercel dashboard, add:
NEXT_PUBLIC_FIREBASE_API_KEY
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN
NEXT_PUBLIC_FIREBASE_PROJECT_ID
# ... other Firebase config
```

3. **Deploy**
```bash
npm run build
vercel --prod
```

### **Mobile App Deployment**

1. **Build for Production**
```bash
cd apps/mobile
expo build:android
expo build:ios
```

2. **Submit to Stores**
```bash
expo submit:android
expo submit:ios
```

## 🔐 Security

### **Authentication**
- Firebase Auth with email/password
- Phone number verification
- Parent consent for minors (under 16)
- ID verification system

### **Data Protection**
- Firestore security rules
- Input validation with Zod
- Secure API endpoints
- HTTPS everywhere

### **Privacy**
- GDPR compliant
- Data minimization
- User consent management
- Secure data deletion

## 🎯 Roadmap

### **Phase 1** ✅ - Foundation
- [x] Authentication system
- [x] Basic job posting
- [x] User profiles
- [x] Admin dashboard

### **Phase 2** ✅ - Core Features
- [x] Real-time chat
- [x] Reviews & ratings
- [x] Push notifications
- [x] Location services

### **Phase 3** ✅ - Advanced Features
- [x] Gamification system
- [x] Payment integration
- [x] Advanced filtering
- [x] Analytics dashboard

### **Phase 4** 🔄 - Scale & Polish
- [ ] Google Maps clustering
- [ ] Advanced search
- [ ] Multi-language support
- [ ] Performance optimization

## 📊 Analytics

### **Key Metrics**
- User registrations and retention
- Job posting and completion rates
- Payment transaction volume
- User satisfaction scores
- Platform safety metrics

### **Monitoring**
- Firebase Analytics
- Crashlytics for error tracking
- Performance monitoring
- User behavior analysis

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### **Code Style**
- TypeScript for type safety
- ESLint + Prettier for formatting
- Conventional commits
- Component-based architecture

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- 📧 Email: support@khidmy.com
- 💬 Discord: [Khidmy Community](https://discord.gg/khidmy)
- 📖 Documentation: [docs.khidmy.com](https://docs.khidmy.com)

## 🙏 Acknowledgments

- Firebase for backend infrastructure
- Expo for mobile development platform
- Vercel for hosting and deployment
- The open-source community

---

**Built with ❤️ for the youth of Kuwait**

*Empowering teens to learn, earn, and grow while building a stronger community.* 
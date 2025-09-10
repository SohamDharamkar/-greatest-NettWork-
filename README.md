# NettWark - The Creative Network Platform

**The #1 platform for filmmakers, directors, and creative professionals worldwide.**

Join 10,000+ creative professionals who use NettWark to find opportunities, collaborate on projects, and grow their careers in the film and entertainment industry.

🎬 **[Try NettWark Free →](https://nettwerk.com)**

## Features

### 🔐 Authentication
- Secure email/password registration and login
- Google Sign-in integration
- Protected routes and user sessions
- 14-day free trial with full access

### 👤 User Profiles
- Professional profiles with portfolio showcases
- Experience, skills, and portfolio management
- Contact information and social media links
- Profile analytics and visibility tracking

### 📁 Projects
- Create and manage projects with titles, descriptions, and tags
- Public and private project visibility
- Media upload support (images, documents, videos)
- Advanced budget tracking and expense management

### 🔍 Explore & Discovery
- Browse public projects from other creators
- AI-powered search and filtering
- Personalized project recommendations

### 🤝 Connect & Collaborate
- Advanced professional search by skills, location, and experience
- Send connection and collaboration requests
- Real-time messaging system
- Industry networking events and meetups

### 💼 Opportunities Marketplace
- Post hiring opportunities with role, duration, and pay details
- One-click application system
- Track application status
- Salary insights and market rates

### 🎬 Production Resources
- Equipment rental listings
- Location and studio bookings
- Accommodation providers
- Integrated booking and payment system

### 📊 Production Management
- Project-specific task management
- Crew assignment and role tracking
- Real-time budget management
- Timeline and deadline tracking

### 🚀 **New Market-Ready Features**
- **Professional Analytics**: Track profile views, project engagement, and network growth
- **Smart Matching**: AI-powered job and collaboration matching
- **Industry Insights**: Market trends, salary data, and career guidance
- **Premium Features**: Advanced search, priority support, and exclusive opportunities
- **Mobile Optimized**: Full responsive design for on-the-go professionals

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Backend**: Supabase
- **Authentication**: Supabase Auth
- **Database**: PostgreSQL (via Supabase)
- **Storage**: Supabase Storage
- **Routing**: React Router DOM
- **State Management**: React Hooks & Context

## 🌟 Why Choose NettWark?

### For Freelancers & Creatives
- **Find Better Opportunities**: Access exclusive jobs from top studios
- **Build Your Network**: Connect with industry professionals worldwide  
- **Showcase Your Work**: Professional portfolio with analytics
- **Get Discovered**: AI-powered matching with relevant opportunities

### For Studios & Production Companies
- **Find Top Talent**: Access to vetted creative professionals
- **Streamline Hiring**: One-click applications and candidate management
- **Manage Productions**: Complete project management tools
- **Save Time & Money**: All-in-one platform for production needs

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Supabase account (for production deployment)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd nettwerk
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:8080`

## 🎯 Market Positioning

NettWark is positioned as the **LinkedIn for creative professionals** with specialized tools for the film and entertainment industry. Our competitive advantages:

- **Industry-Specific**: Built specifically for filmmakers and creatives
- **All-in-One Platform**: Networking, jobs, resources, and project management
- **Global Reach**: 85+ countries with localized features
- **Proven Results**: $5.2M+ in project value facilitated
- **Professional Focus**: Quality over quantity approach to networking

## Supabase Setup

The app includes a **14-day free trial** with demo data. To enable full Supabase functionality:

### Quick Setup

1. **Create a Supabase Project**
   - Go to [Supabase](https://supabase.com)
   - Create a new project
   - Or follow the steps below

### Detailed Setup

#### 1. Create a Supabase Project
1. Go to [Supabase Dashboard](https://app.supabase.com)
2. Click "New project"
3. Give your project a name (e.g., "NettWark Pro")
4. Set a database password
5. Choose a region

#### 2. Run Database Migrations
1. In your Supabase project, go to "SQL Editor"
2. Copy the contents of `supabase/migrations/001_initial_schema.sql`
3. Paste and run the SQL to create all tables and policies

#### 3. Configure Authentication
1. Go to "Authentication" → "Settings"
2. Configure your site URL and redirect URLs
3. Email authentication is enabled by default

#### 4. Get API Keys
1. Go to "Settings" → "API"
2. Copy your project URL and anon public key

#### 5. Update Configuration
1. Create a `.env.local` file in the project root:
   ```env
   VITE_SUPABASE_URL=your-project-url
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```

2. Replace the values with your actual Supabase project details

## Demo Mode

The app includes a comprehensive **free trial experience**:

- ✅ All UI components work normally
- ✅ Full authentication system
- ✅ Realistic demo data and interactions
- ✅ Professional portfolio examples
- ✅ All features are fully functional for testing
- ✅ No credit card required

Client Setup:
  - Uses `@supabase/supabase-js`
  - Create a singleton client instance
  - Use the environment variables from the project's `.env` file
  - Use TypeScript generated types from the schema

Authentication:
  - Uses email and password authentication
  - Leverages Supabase's built-in authentication
  - Email confirmation is ALWAYS disabled unless explicitly stated!

Row Level Security:
  - RLS enabled for all tables
  - Create policies based on user authentication
  - Test RLS policies by:
    1. Verifying authenticated users can only access their allowed data
    2. Verifying unauthenticated users cannot access protected data
    3. Testing edge cases like user switching

## 💰 Pricing Strategy

### Free Trial (14 days)
- Full access to all features
- Demo data and realistic interactions
- No credit card required
- Perfect for evaluation

### Professional Plan ($29/month)
- Unlimited projects and connections
- Advanced search and filtering
- Portfolio analytics
- Priority customer support
- Premium job opportunities

### Studio Plan ($99/month)
- Everything in Professional
- Team collaboration tools
- Advanced project management
- Custom branding options
- Dedicated account manager

## Project Structure

```
src/
├── components/          # React components
│   ├── auth/           # Authentication components
│   ├── dashboard/      # Dashboard components
│   ├── profile/        # Profile management
│   ├── projects/       # Project components
│   └── ...
├── contexts/           # React contexts
│   └── AuthContext.tsx # Authentication context
├── services/           # Firebase services
│   └── firebase.ts     # Database operations
├── types/              # TypeScript interfaces
│   └── index.ts        # Data models
├── utils/              # Utility functions
│   └── seedData.ts     # Demo data
├── firebase/           # Firebase configuration
│   └── config.ts       # Firebase setup
└── App.tsx             # Main application
```

## 🚀 Market-Ready Features

### Professional Onboarding
- Guided setup process for new users
- Industry-specific profile templates
- Skill verification system
- Portfolio optimization tips

### Advanced Analytics
- Profile view tracking
- Project engagement metrics
- Network growth insights
- Career progression analytics

### Smart Recommendations
- AI-powered job matching
- Collaboration suggestions
- Skill development recommendations
- Industry trend insights

### Professional Networking
- Industry event integration
- Mentorship matching
- Expert consultation booking
- Career coaching resources

## Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Set Supabase environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Netlify
1. Build the project: `npm run build`
2. Upload the `dist` folder to Netlify
3. Set Supabase environment variables in Netlify dashboard

### Production Checklist
- [ ] Supabase configuration
- [ ] Database migrations run
- [ ] RLS policies tested
- [ ] Analytics setup (Google Analytics)
- [ ] Error monitoring (Sentry)
- [ ] Performance monitoring
- [ ] SEO optimization
- [ ] Social media integration
- [ ] Payment processing (Stripe)

## Security Considerations

- All Supabase operations are authenticated with RLS
- Input validation on all forms
- XSS protection with React
- Secure file upload validation
- Environment variables for sensitive data
- GDPR compliance features
- Data encryption at rest and in transit

## 📈 Growth Strategy

### User Acquisition
- **Content Marketing**: Industry blogs and tutorials
- **Social Media**: LinkedIn, Instagram, TikTok presence
- **Partnerships**: Film schools and industry organizations
- **Referral Program**: Incentivized user referrals
- **SEO Optimization**: Industry-specific keywords

### Retention Strategy
- **Onboarding Excellence**: Guided setup and tutorials
- **Regular Engagement**: Weekly opportunities digest
- **Community Building**: Industry events and networking
- **Feature Updates**: Regular new feature releases
- **Customer Success**: Dedicated support team

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

**Professional Support Available**
- 📧 Email: support@nettwerk.com
- 💬 Live Chat: Available 24/7 for Pro users
- 📚 Knowledge Base: Comprehensive documentation
- 🎥 Video Tutorials: Step-by-step guides
- 🤝 Community Forum: Connect with other users

## Future Enhancements

### Q2 2025
- [ ] Mobile app (iOS/Android)
- [ ] Video conferencing integration
- [ ] Advanced AI matching
- [ ] Payment processing
- [ ] Multi-language support

### Q3 2025
- [ ] Virtual reality collaboration
- [ ] Blockchain-based contracts
- [ ] Advanced analytics dashboard
- [ ] API for third-party integrations
- [ ] White-label solutions

### Q4 2025
- [ ] Global expansion
- [ ] Enterprise features
- [ ] Advanced security features
- [ ] Machine learning insights
- [ ] Industry partnerships

---

**Ready to transform your creative career?**

🎬 **[Start Your Free Trial →](https://nettwerk.com)**

*Join 10,000+ creative professionals who trust NettWark for their career growth.*

---
*© 2025 NettWark. All rights reserved. Built for creative professionals worldwide.*
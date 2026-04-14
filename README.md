# JHFlix - Jharkhand's Digital Entertainment Platform

<div align="center">

![JHFlix Logo](https://img.shields.io/badge/JHFlix-OTT%20Platform-red?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38B2AC?style=for-the-badge&logo=tailwind-css)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma)

**Jharkhand ka Apna Digital Entertainment Ecosystem**

[Live Demo](#) • [Report Bug](https://github.com/jitenkr2030/JHFlix/issues) • [Request Feature](https://github.com/jitenkr2030/JHFlix/issues)

</div>

## 📖 About

JHFlix is a comprehensive regional OTT (Over-The-Top) platform dedicated to showcasing Jharkhand's rich cultural heritage, cinema, music, and local talent. Built with modern web technologies, it provides a Netflix-like experience specifically tailored for regional content in Nagpuri, Santali, Khortha, and other local languages.

### 🎯 Mission

- **Preserve Culture**: Digitally archive and promote Jharkhand's tribal culture, traditional music, and dance
- **Empower Creators**: Provide a platform for local artists, filmmakers, and musicians to showcase their talent
- **Entertain Users**: Deliver affordable, high-quality regional entertainment to audiences worldwide
- **Grow Business**: Create sustainable revenue opportunities for local businesses through advertising

## ✨ Key Features

### 🎬 **Content Streaming**
- HD/4K video streaming with adaptive bitrate
- Multiple audio language support
- Subtitle functionality
- Offline downloads for premium users
- Continue watching across devices

### 👥 **Multi-Profile System**
- Up to 5 user profiles per account
- Kids profile with content filtering
- Personalized recommendations
- Individual watchlists and preferences

### 🎭 **Regional Content Categories**
- **Movies**: Nagpuri, Santali, Khortha films
- **Web Series**: Youth stories, rural life, crime drama
- **Music**: Folk songs, albums, DJ tracks
- **Culture**: Festivals, tribal dance, documentaries
- **Live Streaming**: Events, stage shows, religious programs

### 💰 **Flexible Monetization**
- **Free Tier**: Ad-supported access to limited content
- **Premium Monthly**: ₹299/month - Ad-free, HD quality, downloads
- **Premium Yearly**: ₹2,990/year - Save 17% with annual billing

### 👨‍💼 **Creator Platform**
- Easy content upload with metadata management
- Real-time analytics and performance metrics
- Revenue sharing from subscriptions and ads
- Creator dashboard with earnings tracking
- Content approval workflow

### 🛡️ **Admin Panel**
- Content moderation and approval system
- User management with role-based access
- Transaction monitoring and revenue analytics
- Platform health monitoring
- Comprehensive reporting tools

## 🏗️ Technology Stack

### Frontend
- **Framework**: Next.js 16 with App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **Components**: shadcn/ui
- **Icons**: Lucide React
- **State Management**: React Hooks, Zustand

### Backend
- **API**: Next.js API Routes
- **Database**: SQLite with Prisma ORM
- **Authentication**: Custom OTP/Email system
- **File Storage**: Local filesystem (configurable for cloud)

### Development Tools
- **Package Manager**: Bun
- **Linting**: ESLint with Next.js config
- **Code Quality**: TypeScript strict mode
- **Version Control**: Git

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ or Bun runtime
- Git
- Modern web browser

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/jitenkr2030/JHFlix.git
   cd JHFlix
   ```

2. **Install dependencies**
   ```bash
   bun install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Configure your database URL and other environment variables.

4. **Set up the database**
   ```bash
   bun run db:push
   ```

5. **Start the development server**
   ```bash
   bun run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📁 Project Structure

```
JHFlix/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/               # API routes
│   │   │   ├── auth/          # Authentication endpoints
│   │   │   ├── videos/        # Video management
│   │   │   ├── subscription/  # Subscription handling
│   │   │   ├── analytics/     # Analytics and reporting
│   │   │   ├── admin/         # Admin operations
│   │   │   └── creator/       # Creator operations
│   │   ├── dashboard/         # User dashboard
│   │   ├── creator/           # Creator dashboard
│   │   ├── admin/             # Admin panel
│   │   ├── video/[id]/        # Video details page
│   │   └── page.tsx           # Homepage
│   ├── components/            # Reusable components
│   │   ├── ui/               # shadcn/ui components
│   │   ├── auth/             # Authentication components
│   │   ├── video/            # Video player components
│   │   ├── profile/          # Profile management
│   │   ├── watchlist/        # Watchlist components
│   │   ├── subscription/     # Subscription components
│   │   ├── upload/           # Content upload
│   │   └── analytics/        # Analytics dashboard
│   └── lib/                  # Utility libraries
├── prisma/
│   └── schema.prisma         # Database schema
├── public/
│   └── uploads/              # User uploaded content
└── docs/                     # Documentation
```

## 🎮 Usage

### For Users
1. **Sign Up**: Create an account using email or mobile OTP
2. **Browse Content**: Explore movies, shows, and music by category or language
3. **Create Profiles**: Set up personalized profiles for family members
4. **Watch & Enjoy**: Stream content online or download for offline viewing
5. **Upgrade**: Subscribe to Premium for ad-free experience and additional features

### For Creators
1. **Apply as Creator**: Submit your application for creator account
2. **Upload Content**: Share your videos with proper metadata and thumbnails
3. **Track Performance**: Monitor views, engagement, and earnings
4. **Engage Audience**: Build your follower base and receive feedback
5. **Earn Revenue**: Get paid through subscription sharing and ad revenue

### For Administrators
1. **Content Moderation**: Review and approve/reject submitted content
2. **User Management**: Manage user accounts and subscriptions
3. **Monitor Platform**: Track analytics, revenue, and system health
4. **Configure Settings**: Update platform preferences and policies
5. **Generate Reports**: Export analytics and financial reports

## 🔧 Configuration

### Environment Variables
Create a `.env.local` file with the following variables:

```env
# Database
DATABASE_URL="file:./db/custom.db"

# Next.js
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key"

# Upload Settings
MAX_FILE_SIZE=2147483648  # 2GB
UPLOAD_DIR="./public/uploads"

# Email (Optional)
SMTP_HOST=""
SMTP_PORT=""
SMTP_USER=""
SMTP_PASS=""

# SMS (Optional)
SMS_API_KEY=""
SMS_API_SECRET=""
```

### Database Setup
The platform uses SQLite by default. To use a different database:

1. Update the `provider` in `prisma/schema.prisma`
2. Install the appropriate database client
3. Update the `DATABASE_URL` environment variable
4. Run `bun run db:push`

## 🧪 Testing

### Linting
```bash
bun run lint
```

### Type Checking
```bash
bun run type-check
```

### Build
```bash
bun run build
```

### Production Start
```bash
bun run start
```

## 📊 Features in Detail

### Authentication System
- **Mobile OTP Login**: Secure phone-based authentication
- **Email Login**: Traditional email/password authentication
- **Session Management**: Secure token-based sessions
- **Password Recovery**: Email-based password reset

### Video Streaming
- **Adaptive Bitrate**: Automatic quality adjustment based on bandwidth
- **Multiple Formats**: Support for MP4, WebM, and other formats
- **Subtitle Support**: SRT, VTT subtitle files
- **Audio Tracks**: Multiple audio language options
- **Playback Controls**: Speed control, quality selection, fullscreen

### Content Management
- **Upload System**: Drag-and-drop file upload with progress tracking
- **Metadata Management**: Title, description, tags, categories
- **Thumbnail Generation**: Automatic or custom thumbnail upload
- **Content Approval**: Admin review before publishing
- **Version Control**: Update and manage content versions

### Analytics & Reporting
- **Real-time Dashboard**: Live performance metrics
- **User Analytics**: Viewing patterns and preferences
- **Revenue Tracking**: Subscription and ad revenue analytics
- **Content Performance**: Most popular and engaging content
- **Export Functionality**: Download reports in CSV format

## 🔒 Security Features

- **Input Validation**: Comprehensive input sanitization
- **SQL Injection Prevention**: Parameterized queries with Prisma
- **XSS Protection**: Content Security Policy and input escaping
- **Rate Limiting**: API endpoint protection
- **File Upload Security**: Type and size validation
- **Authentication**: Secure session management

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Configure environment variables
3. Deploy automatically on push to main branch

### Docker
```bash
# Build the image
docker build -t jhflix .

# Run the container
docker run -p 3000:3000 jhflix
```

### Traditional Hosting
```bash
# Build for production
bun run build

# Start the production server
bun run start
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Development Guidelines
- Follow the existing code style
- Write TypeScript types for all functions
- Add comments for complex logic
- Test your changes thoroughly
- Update documentation as needed

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Next.js Team** - For the amazing framework
- **shadcn/ui** - For the beautiful component library
- **Prisma** - For the excellent ORM
- **Tailwind CSS** - For the utility-first CSS framework
- **Jharkhand Artists** - For inspiring this platform

## 📞 Contact

- **Project Maintainer**: [jitenkr2030](https://github.com/jitenkr2030)
- **Email**: contact@jhflix.com
- **Website**: [https://jhflix.com](https://jhflix.com)

## 🗺️ Roadmap

### Phase 1 (Current) ✅
- [x] Basic streaming functionality
- [x] User authentication
- [x] Creator platform
- [x] Admin panel
- [x] Subscription system

### Phase 2 (Upcoming)
- [ ] Mobile apps (iOS/Android)
- [ ] Live streaming capabilities
- [ ] AI-powered recommendations
- [ ] Social features (comments, ratings)
- [ ] Multi-language subtitles

### Phase 3 (Future)
- [ ] VR/AR content support
- [ ] E-commerce integration
- [ ] Educational content
- [ ] Offline mode for rural areas
- [ ] Blockchain-based creator payments

---

<div align="center">

**Made with ❤️ for Jharkhand**

[⭐ Star this repo](https://github.com/jitenkr2030/JHFlix) • [🐛 Report Issues](https://github.com/jitenkr2030/JHFlix/issues) • [📖 Documentation](https://github.com/jitenkr2030/JHFlix/wiki)

</div>
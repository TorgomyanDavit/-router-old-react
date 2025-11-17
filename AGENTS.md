# AGENTS.md

## Project Overview

This is a **React-based admin panel application** built with **Razzle** (Server-Side Rendering framework) for managing an announcement/marketplace platform. The application appears to be for an Arab-focused platform based on the branding assets.

### Tech Stack

- **Framework**: Razzle v3.4.5 (React SSR with Webpack 4)
- **React**: v16.8.6
- **TypeScript**: v3.5.3
- **Routing**: React Router DOM v5.0.0
- **State Management**: Component state (class-based components)
- **Styling**: SCSS with custom components
- **Build Tool**: Webpack 4.28.4
- **Package Manager**: npm

### Key Features

1. **User Management**
   - User listing and details
   - User announcement management
   - Block user functionality

2. **Announcement Management**
   - Multiple status workflows: Approved, Pending, In Review, Featured, Rejected, Expired
   - Announcement details views for each status
   - Edit capabilities for different statuses
   - Featured announcements section

3. **Administrative Functions**
   - Dashboard
   - Settings
   - Reports
   - Push Notifications
   - Support system

4. **Authentication**
   - Sign-in page (currently in development with commented code)
   - Route-based authorization system

### Architecture

#### Routing System
The application uses a **custom decorator-based routing system**:
- `@byRoute` decorator for public routes
- Route service manages authorized and unauthorized routes
- Dynamic route registration via decorators
- Routes defined in `src/platform/constants/routes.ts`

#### Project Structure
```
src/
├── @types/              # TypeScript definitions
├── app.tsx              # Main App component with routing
├── assets/              # Fonts, images, and styles
│   ├── fonts/          # Custom fonts (BressayBold, FreightDispBlack, icomoon)
│   ├── images/         # UI assets and branding
│   └── styles/         # SCSS organized by components, pages, and global
├── client.tsx          # Client-side entry point
├── index.tsx           # Application entry
├── modules/            # Feature modules (currently signin)
├── platform/           # Core platform code
│   ├── constants/      # Routes and other constants
│   ├── decorators/     # Route and generic decorators
│   └── services/       # Route service and utilities
└── server.tsx          # SSR server configuration
```

#### Styling Architecture
- **Global styles**: Reset, forms, icons, helpers, page layouts
- **Component styles**: Modals, tables, pagination, sidebar, select, page loader
- **Page styles**: Dashboard, signin, user details, announcements, notifications, settings, support
- **Package styles**: Alertify, react-ladda

### Notable Dependencies

**UI/UX Libraries:**
- `alertifyjs` - Notifications
- `react-modal` - Modal dialogs
- `react-ladda` - Loading buttons
- `react-lottie` - Animations
- `react-slick` - Carousels
- `react-responsive` - Responsive design
- `react-notifications` - Toast notifications
- `react-collapsible` - Collapsible components

**Maps & Location:**
- `react-google-maps` - Google Maps integration
- `react-geocode` - Geocoding
- `react-yandex-maps` - Yandex Maps integration

**Social & Analytics:**
- `react-facebook-login` - Facebook authentication
- `react-google-login` - Google authentication
- `react-ga` - Google Analytics

**Real-time Communication:**
- `@microsoft/signalr` - SignalR for real-time updates
- `socket.io-client` - WebSocket communication

**SEO & Meta:**
- `react-helmet` - Document head management
- `react-meta-tags` - Meta tag management
- `react-schemaorg` - Schema.org structured data
- `react-seo-meta-tags` - SEO optimization

**Utilities:**
- `moment` - Date/time manipulation
- `jsbarcode` - Barcode generation
- `copy-to-clipboard` - Clipboard operations
- `react-wheel-of-prizes` - Gamification component

### Development Scripts

```bash
npm start              # Development mode with HMR
npm run build          # Production build (PORT=7800)
npm run build:staging  # Staging build
npm run start:prod     # Run production build
npm run start:staging  # Run staging build
npm test              # Jest tests
npm run lint          # TSLint check
npm run lint:fix      # Auto-fix linting issues
```

### Configuration Files

- `razzle.config.js` - Razzle configuration
- `tsconfig.json` - TypeScript configuration
- `tsconfig.prod.json` - Production TypeScript config
- `tslint.json` - Linting rules
- `gulpfile.js` - Gulp tasks (likely for deployment)

### SSR Configuration

The application uses Razzle's dual-webpack setup:
- **Client bundle**: Served via webpack-dev-server on port 3001 (dev)
- **Server bundle**: Runs on port 3000 (configurable via env)
- **Hot Module Replacement**: Both client and server with HMR
- **Build target**: Configurable via `BUILD_TARGET` env variable

### Environment Variables

The application supports:
- `PORT` - Server port (default: 3000)
- `HOST` - Server host (default: 0.0.0.0)
- `NODE_ENV` - Environment mode
- `BUILD_TARGET` - 'client' or 'server'
- `RAZZLE_*` - Custom environment variables

### Current State (as of January 2024)

The project was initialized with:
- Complete UI/UX setup with SCSS styling
- Routing infrastructure with custom decorators
- Sign-in module (with commented implementation)
- Full admin panel route structure
- Asset management (fonts, images, icons)
- Multiple third-party integrations
- SSR configuration
- TypeScript setup with strict typing

### Development Status

**Implemented:**
- ✅ Project scaffolding and build configuration
- ✅ Routing system with decorators
- ✅ Style architecture (SCSS modules)
- ✅ TypeScript configuration
- ✅ SSR setup with Razzle
- ✅ Route constants for entire admin panel
- ✅ Asset management (fonts, images)

**In Progress/TODO:**
- ⚠️ Sign-in authentication logic (currently commented)
- ⚠️ Module implementations (only signin skeleton exists)
- ⚠️ API controllers integration
- ⚠️ Component implementations

### Notes

- The project uses class-based components (React 16.8.6)
- TypeScript is configured but not strictly enforced everywhere
- Many UI dependencies suggest a rich admin interface
- SignalR and Socket.io indicate real-time features
- Multiple map providers (Google, Yandex) for regional support
- Social login integration planned
- SEO-focused with multiple meta tag libraries

---

## Agent Activity Log

### Initial Repository Setup (January 9, 2024)

**Commit:** `02131b2 - first add`

Complete project initialization with full boilerplate setup including:
- Razzle-based React SSR application structure
- TypeScript configuration and type definitions
- Custom routing system with decorator pattern
- Comprehensive SCSS architecture
- Admin panel route structure (users, announcements, settings, reports, push notifications, support)
- Asset integration (custom fonts, icons, images)
- Third-party library setup (maps, social auth, real-time communication, SEO)
- Development and production build scripts
- Linting configuration

This establishes the foundation for a full-featured admin panel for an announcement/marketplace platform.

---

*Last updated: 2024-01-09*  
*Generated by Continue Agent*

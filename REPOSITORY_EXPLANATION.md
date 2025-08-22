# Expo Repository Explanation

## Overview

This is the main **Expo monorepo** - a comprehensive open-source platform for building universal native applications that run on Android, iOS, and the web using React and JavaScript. The repository contains the complete Expo ecosystem including the SDK, CLI tools, documentation, apps, and supporting infrastructure.

## What is Expo?

Expo is an open-source platform that provides:
- **Universal Runtime**: Run the same code on multiple platforms
- **Expo SDK**: A comprehensive collection of libraries and APIs for native functionality
- **Development Tools**: CLI, development client, and debugging tools
- **Expo Go**: A client app for testing and developing Expo applications
- **Documentation**: Complete guides and API references

## Repository Structure

This monorepo is organized using Yarn workspaces and contains several key directories:

### 📦 `/packages/` - The Expo SDK
The heart of Expo - contains all SDK packages that provide native functionality:

- **Core Packages**:
  - `expo/` - The main Expo SDK package
  - `@expo/cli` - The Expo CLI tool
  - `@expo/config` - Configuration management
  - `@expo/metro-config` - Metro bundler configuration

- **Native Modules** (150+ packages):
  - `expo-camera` - Camera functionality
  - `expo-notifications` - Push notifications
  - `expo-location` - Location services
  - `expo-audio` - Audio playback and recording
  - `expo-image` - Advanced image component
  - `expo-sensors` - Device sensors (accelerometer, gyroscope, etc.)
  - `expo-auth-session` - Authentication flows
  - And many more...

- **Development Tools**:
  - `create-expo` - Project scaffolding tool
  - `expo-dev-client` - Custom development client
  - `expo-doctor` - Project health checker

### 🏗️ `/apps/` - Development and Test Applications

- **`expo-go/`** - The official Expo Go client app source code
- **`bare-expo/`** - A bare React Native app used for testing SDK packages
- **`native-component-list/`** - Demo app showcasing all Expo SDK components
- **`test-suite/`** - Automated test suite for SDK functionality
- **`notification-tester/`** - App for testing push notifications
- **`router-e2e/`** - End-to-end tests for Expo Router

### 📚 `/docs/` - Documentation Source
Contains the source code for the official Expo documentation website (docs.expo.dev):
- API references
- Guides and tutorials
- Examples and best practices

### 🎨 `/templates/` - Project Templates
Ready-to-use project templates created when running `npx create-expo-app`:
- Default template
- Tabs template
- Navigation template
- TypeScript variants

### 🔧 `/tools/` - Build and Development Tools
Internal tools for repository management:
- Build scripts
- Release automation
- CI/CD utilities
- Development workflow tools

### ⚛️ `/react-native-lab/` - React Native Fork
Expo's fork of React Native used specifically for building Expo Go.

## Key Features and Capabilities

### 1. **Universal Development**
- Write once, run everywhere (iOS, Android, Web)
- Shared business logic across platforms
- Platform-specific optimizations when needed

### 2. **Rich SDK**
- 150+ packages providing native functionality
- Consistent APIs across platforms
- Regular updates and maintenance

### 3. **Development Experience**
- Hot reloading and fast refresh
- Over-the-air updates
- Easy debugging and testing
- TypeScript support

### 4. **Build and Deploy**
- EAS Build for cloud building
- EAS Submit for app store submissions
- EAS Update for over-the-air updates

## Development Workflow

### Setting Up the Development Environment

1. **Requirements**:
   - Node.js LTS
   - Git with git-lfs
   - Ruby 3.3+
   - Yarn package manager

2. **Installation**:
   ```bash
   git clone https://github.com/expo/expo.git
   cd expo
   yarn install
   ```

3. **Platform Setup**:
   - For docs: `npm run setup:docs`
   - For Android/iOS: `npm run setup:native`

### Testing Your Changes

#### **Using bare-expo** (Recommended)
The `bare-expo` app is the primary development environment:
- Links to all SDK packages in development
- Runs test-suite and native-component-list
- Supports iOS and Android testing
- Easier to set up than Expo Go

#### **Testing Workflow**
1. Make changes to SDK packages
2. Test in `bare-expo` app
3. Run automated tests in `test-suite`
4. Manual testing in `native-component-list`

### Code Organization

#### **Monorepo Benefits**
- **Shared Dependencies**: Common tools and configurations
- **Atomic Changes**: Update multiple packages together
- **Simplified Testing**: Test interactions between packages
- **Consistent Versioning**: Coordinated releases

#### **Package Structure**
Each package typically contains:
```
expo-[package-name]/
├── src/                 # TypeScript source
├── android/             # Android native code
├── ios/                 # iOS native code
├── web/                 # Web implementation
├── __tests__/           # Unit tests
├── README.md
└── package.json
```

## Contributing Guidelines

### **Areas Open for Contributions**
- SDK packages (`/packages/`)
- Documentation (`/docs/`)
- Templates (`/templates/`)
- Guides (`/guides/`)
- Test applications (`/apps/`)

### **Development Recommendations**
- Use `bare-expo` for SDK development (not Expo Go)
- Write tests for new features
- Follow existing code style and patterns
- Update documentation for API changes

### **Pull Request Process**
1. Fork the repository
2. Create a feature branch
3. Make your changes with tests
4. Run linting and tests
5. Submit PR with clear description

## Architecture Highlights

### **Expo Modules API**
Modern architecture for creating native modules:
- Automatic code generation
- Type-safe JavaScript/TypeScript APIs
- Consistent platform abstractions
- Simplified native code

### **Config System**
Unified configuration management:
- `app.json` / `app.config.js` for app configuration
- Plugin system for extending functionality
- Environment-specific configurations

### **Metro Integration**
Custom Metro configuration for:
- Monorepo support
- Asset handling
- Platform-specific code resolution
- Development optimizations

## Build and Release Process

### **Continuous Integration**
- Automated testing on iOS and Android
- Package publishing to npm
- Documentation deployment
- Release automation

### **Versioning Strategy**
- Semantic versioning for individual packages
- Coordinated SDK releases
- Beta and canary releases for testing

## Getting Started as a User

### **Create a New Project**
```bash
npx create-expo-app MyApp
cd MyApp
npx expo start
```

### **Add to Existing React Native Project**
```bash
npm install expo
npx install-expo-modules
```

### **Key Commands**
- `npx expo start` - Start development server
- `npx expo build` - Build app for production
- `npx expo publish` - Publish over-the-air update

## Resources and Links

- **Documentation**: https://docs.expo.dev
- **API Reference**: https://docs.expo.dev/versions/latest/
- **Community**: https://chat.expo.dev (Discord)
- **Blog**: https://expo.dev/blog
- **Twitter**: @expo

## Repository Statistics

- **Languages**: TypeScript, JavaScript, Java, Swift, Objective-C
- **Packages**: 150+ SDK packages
- **Apps**: 10+ development and test applications
- **License**: MIT
- **Maintained by**: Expo team and open-source contributors

This repository represents one of the largest and most comprehensive React Native ecosystems, providing everything needed to build, test, and deploy universal applications across multiple platforms.
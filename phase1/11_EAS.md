# Phase 10: Expo Application Services (EAS)

> Building features is only part of mobile development. Professional mobile engineers must know how to create development builds, test applications on real devices, manage environments, and generate production-ready binaries. Expo Application Services (EAS) provides the infrastructure that bridges development and deployment.

---

# 10.1 Understanding EAS

Before creating builds, understand why EAS exists and how it fits into the Expo ecosystem.

## What is EAS?

### Fundamentals

* [ ] What is Expo Application Services (EAS)
* [ ] Why EAS Exists
* [ ] Limitations of Expo Go
* [ ] Cloud Build Infrastructure
* [ ] Development to Production Workflow

### EAS Services Overview

* [ ] EAS Build
* [ ] EAS Submit
* [ ] EAS Update
* [ ] EAS Metadata

### Professional Benefits

* [ ] Real Device Testing
* [ ] Native Module Support
* [ ] CI/CD Integration
* [ ] Production Deployment Workflows

---

# 10.2 Expo Go vs Development Builds

One of the most important concepts in modern Expo development.

## Expo Go

### Understanding Expo Go

* [ ] What is Expo Go
* [ ] How Expo Go Works
* [ ] Development Workflow

### Advantages

* [ ] Fast Iteration
* [ ] Zero Native Configuration
* [ ] Easy Device Testing

### Limitations

* [ ] Limited Native Modules
* [ ] Shared Runtime Environment
* [ ] Production Differences

---

## Development Builds

### Understanding Dev Builds

* [ ] What is a Development Build
* [ ] Why Dev Builds Exist
* [ ] Native Runtime Ownership

### Benefits

* [ ] Custom Native Modules
* [ ] Production-Like Environment
* [ ] Better Debugging

### Real-World Usage

* [ ] Team Development
* [ ] QA Testing
* [ ] Enterprise Applications

---

# 10.3 EAS Project Setup

Prepare an Expo project for EAS workflows.

## Configuration

### Initial Setup

* [ ] Install EAS CLI
* [ ] Configure Expo Account
* [ ] Link Project to Expo
* [ ] Verify Configuration

### Project Files

* [ ] Understanding `eas.json`
* [ ] Build Profiles
* [ ] Environment Configurations

### Validation

* [ ] Project Health Checks
* [ ] Configuration Verification

---

# 10.4 Creating Custom Development Builds

Development builds are the foundation of professional Expo workflows.

## Development Build Fundamentals

### Build Configuration

* [ ] Development Build Profiles
* [ ] Android Development Builds
* [ ] iOS Development Builds

### Build Process

* [ ] Generate Development Build
* [ ] Install on Device
* [ ] Connect to Metro

### Development Workflow

* [ ] Local Development
* [ ] Live Reloading
* [ ] Native Feature Testing

---

# 10.5 Running Builds on Real Devices

Real devices reveal issues that emulators cannot.

## Device Testing

### Android Testing

* [ ] Physical Android Device Setup
* [ ] Install APK
* [ ] Install AAB Awareness

### iOS Testing

* [ ] TestFlight Awareness
* [ ] Device Registration
* [ ] Internal Testing

### Validation

* [ ] Performance Testing
* [ ] UI Validation
* [ ] Permission Testing
* [ ] Sensor Testing

---

# 10.6 Build Profiles

Different environments require different configurations.

## Environment Management

### Understanding Build Profiles

* [ ] Development Profile
* [ ] Preview Profile
* [ ] Production Profile

### Configuration

* [ ] Environment Variables
* [ ] Build Settings
* [ ] API Configuration

### Best Practices

* [ ] Environment Separation
* [ ] Secrets Management
* [ ] Secure Configuration

---

# 10.7 Multiple App Variants

Most production applications have multiple versions.

## Variant Management

### Understanding Variants

* [ ] What are App Variants
* [ ] Development Apps
* [ ] Staging Apps
* [ ] Production Apps

### Configuration

* [ ] App Names
* [ ] Package Identifiers
* [ ] Bundle Identifiers

### Environment Isolation

* [ ] Development APIs
* [ ] Staging APIs
* [ ] Production APIs

---

## White Label Awareness

### Fundamentals

* [ ] White Label Applications
* [ ] Multi-Brand Support
* [ ] Environment-Based Branding

---

# 10.8 Build Architecture

Understanding the mobile build process is important for debugging and deployment.

## Mobile Build Fundamentals

### Android Builds

* [ ] APK
* [ ] AAB
* [ ] Signing Concepts

### iOS Builds

* [ ] IPA Files
* [ ] Certificates Awareness
* [ ] Provisioning Profiles Awareness

### Build Lifecycle

* [ ] Source Code
* [ ] Compilation
* [ ] Packaging
* [ ] Distribution

---

# 10.9 Environment Variables & Secrets

Professional applications require environment-specific configurations.

## Configuration Management

### Environment Variables

* [ ] What are Environment Variables
* [ ] Public Variables
* [ ] Private Variables

### Secrets

* [ ] API Keys
* [ ] Third-Party Credentials
* [ ] Secure Storage of Secrets

### Best Practices

* [ ] Never Commit Secrets
* [ ] Environment Isolation
* [ ] Secret Rotation Awareness

---

# 10.10 Testing Strategy

Before shipping applications, they must be tested across environments.

## Testing Layers

### Development Testing

* [ ] Local Device Testing
* [ ] Emulator Testing

### QA Testing

* [ ] Internal Builds
* [ ] Beta Testing

### Production Validation

* [ ] Release Candidate Testing
* [ ] Final Verification

---

# 10.11 EAS Update (OTA Updates)

One of Expo's most powerful production features.

## Over-The-Air Updates

### Fundamentals

* [ ] What is EAS Update
* [ ] OTA Update Concept
* [ ] Update Channels

### Workflow

* [ ] Publish Updates
* [ ] Deploy Changes
* [ ] Rollback Updates

### Best Practices

* [ ] Safe Releases
* [ ] Gradual Rollouts
* [ ] Version Management

---

# Practice Checklist

* [ ] Install and configure EAS CLI
* [ ] Configure eas.json
* [ ] Create development builds
* [ ] Run builds on physical devices
* [ ] Configure environments
* [ ] Create multiple build profiles
* [ ] Manage app variants
* [ ] Configure secrets
* [ ] Publish OTA updates
* [ ] Debug build issues

---

# Mini Project

## Production-Ready Study Tracker

### Build Requirements

* [ ] Development Build
* [ ] Staging Build
* [ ] Production Build

### Environment Setup

* [ ] Separate APIs
* [ ] Separate Configurations
* [ ] Environment Variables

### Testing

* [ ] Android Device Testing
* [ ] iOS Testing Awareness
* [ ] Release Validation

### Deployment Readiness

* [ ] OTA Updates
* [ ] Versioning Strategy
* [ ] Build Documentation

---

# Completion Checklist

Before moving to Authentication & Security, you should be able to:

* [ ] Explain what EAS is and why it matters
* [ ] Understand Expo Go limitations
* [ ] Create custom development builds
* [ ] Test applications on real devices
* [ ] Configure multiple environments
* [ ] Manage multiple app variants
* [ ] Use build profiles effectively
* [ ] Configure secrets securely
* [ ] Publish OTA updates
* [ ] Operate a professional Expo workflow

---

# Veteran Concepts

## Release Engineering

* [ ] Release Pipelines
* [ ] Build Automation
* [ ] Environment Promotion
* [ ] Rollback Strategies

## CI/CD Awareness

* [ ] GitHub Actions Integration
* [ ] Automated Builds
* [ ] Automated Testing
* [ ] Automated Deployments

## Enterprise Mobile Operations

* [ ] Staging Infrastructure
* [ ] Production Infrastructure
* [ ] Feature Flags
* [ ] Release Channels

---

# Veteran Mental Model

```text
Development
    ↓
Expo Go
    ↓
Development Build
    ↓
Preview Build
    ↓
QA Testing
    ↓
Production Build
    ↓
App Store / Play Store
    ↓
EAS Update (OTA)
```

---

# Next Phase

➡️ Phase 11: Authentication & Security

* Authentication Fundamentals
* JWT Authentication
* OAuth
* Google Login
* Apple Login
* SecureStore
* Protected Routes
* Session Management
* API Security
* Mobile Security Best Practices

# Phase 4: Expo Router (Modern Routing)

> Expo Router introduces file-based routing inspired by modern web frameworks. Instead of manually configuring every route, routes are automatically generated from your folder structure, resulting in cleaner, scalable, and production-ready navigation architecture.

---

# 4.1 Understanding Expo Router

## Why Expo Router Exists

### Routing Evolution

* [ ] Traditional React Navigation Setup
* [ ] Limitations of Manual Route Configuration
* [ ] File-Based Routing Concept
* [ ] Convention over Configuration
* [ ] Benefits of Expo Router

### Core Concepts

* [ ] How Expo Router Works
* [ ] Route Generation
* [ ] Navigation Architecture
* [ ] URL-Based Navigation
* [ ] Cross-Platform Routing

### Expo Router vs React Navigation

* [ ] Similarities
* [ ] Differences
* [ ] When to Use Each
* [ ] Production Use Cases

---

# 4.2 File-Based Routing Fundamentals

Expo Router creates routes automatically based on files and folders.

## App Directory Structure

### Understanding the app Directory

* [ ] What is the `app/` Directory
* [ ] Route Generation Rules
* [ ] Folder-Based Navigation
* [ ] Route Hierarchy

### Route Mapping

* [ ] File → Route Mapping
* [ ] Folder → Route Group Mapping
* [ ] Nested Route Mapping

### Best Practices

* [ ] Route Organization
* [ ] Feature-Based Route Structure
* [ ] Scalable Folder Architecture

---

# 4.3 Static Routes

Static routes represent fixed pages within the application.

## Fundamentals

### Creating Static Routes

* [ ] Creating Route Files
* [ ] Route Naming Rules
* [ ] Index Routes

### Navigation

* [ ] Linking Between Routes
* [ ] Programmatic Navigation
* [ ] Route Redirection

### Practical Examples

* [ ] Home Screen
* [ ] About Screen
* [ ] Settings Screen
* [ ] Contact Screen

---

# 4.4 Dynamic Routes

Dynamic routes allow screens to display content based on route parameters.

## Dynamic Route Fundamentals

### Route Parameters

* [ ] What are Dynamic Routes
* [ ] Creating `[id]` Routes
* [ ] Accessing Route Parameters
* [ ] Route Parameter Validation

### Examples

* [ ] Product Details
* [ ] User Profiles
* [ ] Blog Articles
* [ ] Order Details

### Advanced Routing

* [ ] Multiple Dynamic Parameters
* [ ] Nested Dynamic Routes
* [ ] Dynamic Route Patterns

---

# 4.5 Route Groups

Route groups organize routes without affecting URLs.

## Groups `(auth)`

### Fundamentals

* [ ] What are Route Groups
* [ ] Creating Route Groups
* [ ] URL Independence
* [ ] Organizational Benefits

### Common Groups

* [ ] `(auth)`
* [ ] `(tabs)`
* [ ] `(admin)`
* [ ] `(dashboard)`

### Best Practices

* [ ] Authentication Separation
* [ ] Feature-Based Grouping
* [ ] Large Application Structure

---

# 4.6 Layouts & Nested Layouts

Layouts define shared UI and navigation structures.

## _layout.tsx

### Fundamentals

* [ ] What is `_layout.tsx`
* [ ] Root Layout
* [ ] Shared Navigation Structure
* [ ] Layout Inheritance

### Usage

* [ ] Global Providers
* [ ] Navigation Containers
* [ ] Shared UI Components

---

## Nested Layouts

### Advanced Layout Structure

* [ ] Child Layouts
* [ ] Nested Navigation
* [ ] Layout Hierarchies
* [ ] Route-Specific Layouts

### Practical Examples

* [ ] Authentication Layout
* [ ] Dashboard Layout
* [ ] Admin Layout
* [ ] Tab Layout

---

# 4.7 Error Handling Routes

## +not-found

### Fundamentals

* [ ] What is `+not-found`
* [ ] Unknown Routes
* [ ] User-Friendly Error Pages

### Best Practices

* [ ] Custom Not Found Screens
* [ ] Recovery Navigation
* [ ] User Experience Design

---

# 4.8 Middleware

Middleware allows route interception before rendering.

## +middleware

### Fundamentals

* [ ] What is Middleware
* [ ] Request Interception
* [ ] Route Validation

### Common Use Cases

* [ ] Authentication Checks
* [ ] Authorization Rules
* [ ] Route Redirection
* [ ] Feature Gating

### Security

* [ ] Protected Content
* [ ] Access Control
* [ ] Session Validation

---

# 4.9 Protected Routes

Most production applications require authentication-based routing.

## Authentication Flows

### Fundamentals

* [ ] Public Routes
* [ ] Protected Routes
* [ ] Authentication Guards

### User Flows

* [ ] Login Flow
* [ ] Logout Flow
* [ ] Session Restoration
* [ ] Unauthorized Access Handling

### Architecture

* [ ] Auth Context Integration
* [ ] Middleware Integration
* [ ] Protected Layouts

---

# 4.10 Stacks in Expo Router

Expo Router builds on React Navigation stacks.

## Stack Navigation

### Fundamentals

* [ ] Stack Setup
* [ ] Route Stacks
* [ ] Screen Registration

### Customization

* [ ] Header Configuration
* [ ] Screen Options
* [ ] Navigation Behavior

### Advanced Concepts

* [ ] Nested Stacks
* [ ] Modal Stacks
* [ ] Shared Layout Navigation

---

# 4.11 Tabs Navigation

Tabs are among the most common mobile navigation patterns.

## JavaScript Tabs

### Fundamentals

* [ ] JS-Based Tabs
* [ ] Tab Configuration
* [ ] Route Organization

---

## Native Tabs

### Fundamentals

* [ ] Native Tabs
* [ ] Platform-Specific Behavior
* [ ] Native Performance Benefits

---

## Custom Tabs

### Advanced Customization

* [ ] Custom Tab Bars
* [ ] Dynamic Icons
* [ ] Custom Animations
* [ ] Advanced Tab UX

---

# 4.12 Drawer Navigation

Drawer navigation is useful for feature-rich applications.

## Fundamentals

* [ ] Drawer Setup
* [ ] Drawer Layouts
* [ ] Drawer Actions

### Customization

* [ ] Custom Drawer Content
* [ ] User Profile Drawer
* [ ] Settings Drawer

### Best Practices

* [ ] Navigation Hierarchy
* [ ] Accessibility
* [ ] Discoverability

---

# 4.13 Splash Screens

The first experience users see when launching an application.

## Splash Screen Fundamentals

### Understanding Splash Screens

* [ ] What is a Splash Screen
* [ ] Launch Experience
* [ ] Brand Identity

### Expo Splash Screen

* [ ] Configuration
* [ ] Custom Splash Screens
* [ ] Delayed App Loading

### Best Practices

* [ ] Loading Strategies
* [ ] Branding Consistency
* [ ] Startup Performance

---

# 4.14 App Icons

Professional applications require platform-specific branding assets.

## App Branding

### Icons

* [ ] App Icon Requirements
* [ ] Android Icons
* [ ] iOS Icons
* [ ] Adaptive Icons

### Branding Assets

* [ ] Launch Assets
* [ ] Marketing Assets
* [ ] Store Assets

### Optimization

* [ ] Resolution Requirements
* [ ] Asset Generation
* [ ] Platform Guidelines

---

# Practice Checklist

* [ ] Create routes using files
* [ ] Build static pages
* [ ] Build dynamic routes
* [ ] Create nested layouts
* [ ] Organize route groups
* [ ] Configure protected routes
* [ ] Implement tabs
* [ ] Implement drawer navigation
* [ ] Configure splash screens
* [ ] Configure app icons

---

# Mini Project

## Production-Ready App Structure

### Features

* [ ] Authentication Flow
* [ ] Protected Dashboard
* [ ] Dynamic Profile Pages
* [ ] Tab Navigation
* [ ] Drawer Navigation
* [ ] Custom Splash Screen
* [ ] Branded App Icons

---

# Completion Checklist

Before moving to State Management, you should be able to:

* [ ] Structure applications using Expo Router
* [ ] Create static and dynamic routes
* [ ] Build nested layouts
* [ ] Implement route groups
* [ ] Configure middleware
* [ ] Protect authenticated routes
* [ ] Use tabs and drawers effectively
* [ ] Configure splash screens and app branding
* [ ] Design scalable navigation architecture

---

# Next Phase

➡️ Phase 5: State Management & Data Fetching

* Context API
* Redux Toolkit
* Zustand
* REST APIs
* Axios
* Async Operations
* React Query / TanStack Query
* Server State Management

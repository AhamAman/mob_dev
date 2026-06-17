## 0.3 Hooks & Forms

Hooks are the foundation of modern React development. Before moving into React Native, you should be comfortable managing state, side effects, user interactions, and forms using React Hooks.

---

### React Hooks Fundamentals

#### Understanding Hooks

* [ ] What are Hooks
* [ ] Why Hooks were introduced
* [ ] Rules of Hooks
* [ ] Functional Components vs Class Components
* [ ] Common Hook Patterns

---

### useState

#### State Fundamentals

* [ ] Understanding Component State
* [ ] State vs Props
* [ ] Creating State with `useState`
* [ ] Updating State Correctly
* [ ] State Re-render Cycle

#### Working with Different Data Types

* [ ] String State
* [ ] Number State
* [ ] Boolean State
* [ ] Object State
* [ ] Array State

#### Best Practices

* [ ] Functional Updates
* [ ] Avoiding State Mutation
* [ ] Derived State
* [ ] State Normalization

---

### useEffect

#### Side Effects Fundamentals

* [ ] What is a Side Effect
* [ ] Why `useEffect` Exists
* [ ] Mapping Lifecycle Methods to `useEffect`

#### Dependency Management

* [ ] Empty Dependency Array
* [ ] Single Dependency
* [ ] Multiple Dependencies
* [ ] Understanding Dependency Arrays
* [ ] Common Dependency Pitfalls

#### Cleanup Functions

* [ ] Component Unmount Cleanup
* [ ] Removing Event Listeners
* [ ] Clearing Timers
* [ ] Preventing Memory Leaks

#### Real-World Usage

* [ ] Fetching API Data
* [ ] Local Storage Synchronization
* [ ] Event Subscriptions
* [ ] Browser API Integration

---

### useRef

#### Fundamentals

* [ ] What is `useRef`
* [ ] Mutable Values
* [ ] Persisting Values Across Renders

#### DOM References

* [ ] Accessing DOM Elements
* [ ] Focusing Inputs
* [ ] Scrolling Elements
* [ ] Measuring Elements

#### Advanced Usage

* [ ] Tracking Previous Values
* [ ] Storing Timers
* [ ] Avoiding Unnecessary Re-renders
* [ ] Imperative Programming Patterns

---

### useCallback

#### Performance Fundamentals

* [ ] Understanding Function Recreation
* [ ] Why `useCallback` Exists
* [ ] Memoized Functions

#### Optimization

* [ ] Stable Function References
* [ ] Preventing Child Re-renders
* [ ] Combining with React.memo

#### Best Practices

* [ ] When to Use `useCallback`
* [ ] When Not to Use `useCallback`
* [ ] Measuring Actual Performance Benefits

---

### Event Handling in React

#### Event Fundamentals

* [ ] Understanding React Events
* [ ] Synthetic Events
* [ ] Event Propagation
* [ ] Bubbling vs Capturing

#### Common Events

* [ ] `onClick`
* [ ] `onChange`
* [ ] `onSubmit`
* [ ] `onFocus`
* [ ] `onBlur`
* [ ] Keyboard Events
* [ ] Mouse Events

#### Event Handling Patterns

* [ ] Inline Event Handlers
* [ ] Named Event Handlers
* [ ] Passing Parameters
* [ ] Preventing Default Behavior
* [ ] Stopping Event Propagation

---

### Forms Fundamentals

#### Understanding Forms

* [ ] Form Submission Lifecycle
* [ ] Managing User Input
* [ ] Form State Management

---

### Controlled Inputs

#### Fundamentals

* [ ] What are Controlled Components
* [ ] State-Driven Inputs
* [ ] Two-Way Data Flow

#### Common Input Types

* [ ] Text Inputs
* [ ] Textareas
* [ ] Select Dropdowns
* [ ] Radio Buttons
* [ ] Checkboxes

#### Benefits

* [ ] Centralized State Management
* [ ] Easier Validation
* [ ] Better Debugging
* [ ] Dynamic Form Logic

---

### Uncontrolled Inputs

#### Fundamentals

* [ ] What are Uncontrolled Components
* [ ] Using Refs with Inputs
* [ ] Native DOM State

#### Usage Scenarios

* [ ] Simple Forms
* [ ] File Uploads
* [ ] Third-Party Integrations

#### Comparison

* [ ] Controlled vs Uncontrolled Inputs
* [ ] Advantages and Trade-offs
* [ ] Choosing the Right Approach

---

### Form Validation

#### Validation Basics

* [ ] Required Fields
* [ ] Length Validation
* [ ] Pattern Validation
* [ ] Email Validation
* [ ] Password Validation

#### User Experience

* [ ] Inline Validation
* [ ] Error Messages
* [ ] Validation Feedback
* [ ] Preventing Invalid Submission

---

### Advanced Form Handling

#### Dynamic Forms

* [ ] Dynamic Input Fields
* [ ] Conditional Inputs
* [ ] Nested Form Data

#### Form Libraries

* [ ] React Hook Form
* [ ] Formik Overview
* [ ] Schema Validation Concepts
* [ ] Zod Basics
* [ ] Yup Basics

---

### Practice Checklist

* [ ] Build a Counter App using `useState`
* [ ] Build a Theme Toggle
* [ ] Build a Search Component
* [ ] Build a Stopwatch using `useRef`
* [ ] Build a Login Form
* [ ] Build a Registration Form
* [ ] Build a Form Validation System
* [ ] Build a Multi-Step Form

---

### Mini Projects

#### Beginner

* [ ] Counter Application
* [ ] Character Counter
* [ ] Notes Input Application

#### Intermediate

* [ ] Login & Registration System
* [ ] Contact Form
* [ ] Expense Entry Form

#### Advanced

* [ ] Multi-Step Form Wizard
* [ ] Dynamic Survey Builder
* [ ] Form Builder Application

---

### Completion Checklist

Before moving ahead, you should be able to:

* [ ] Manage local state confidently
* [ ] Handle side effects correctly
* [ ] Use refs without causing re-renders
* [ ] Optimize components with `useCallback`
* [ ] Handle React events effectively
* [ ] Build controlled forms
* [ ] Implement form validation
* [ ] Use React Hook Form in real projects
